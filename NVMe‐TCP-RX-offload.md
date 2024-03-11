This page describes how to enable the Nvidia NVMe-TCP RX offload on Ubuntu 22.04 LTS. For other Linux distributions, some package names and file paths might be different but the procedure should be identical.

# Kernel setup

Some of the packages you will need:

    sudo apt install -y git make gcc flex bison libssl-dev libelf-dev libncurses-dev

Clone this repo and checkout the `rx-purestorage` branch.

    git clone --single-branch --depth=1 --branch rx-purestorage https://github.com/aaptel/linux.git nvme-offload-rx-purestorage
    cd nvme-offload-rx-purestorage

Use your current kernel as a starting config, enable a couple of options, compile and install.

    # make sure you are on the right branch "rx-purestorage"
    git branch -v

    # copy running kernel config
    cp /boot/config-$(uname -r) .config    

    # we don't use these options
    sed -e 's/^CONFIG_SYSTEM_TRUSTED_KEYS.*/CONFIG_SYSTEM_TRUSTED_KEYS=""/' -i .config
    sed -e 's/^CONFIG_SYSTEM_REVOCATION_KEYS.*/CONFIG_SYSTEM_REVOCATION_KEYS=""/' -i .config
    # enable options required by the offload and set a custom kernel name
    ./scripts/config  -e ULP_DDP -e MLX5_EN_NVMEOTCP --set-str LOCALVERSION "-rx-offload"

    # regen the config
    make olddefconfig

    # Make sure, that kernel will be compiled with the required option
    grep 'CONFIG_ULP_DDP\|CONFIG_MLX5_EN_NVMEOTCP' .config
    > CONFIG_ULP_DDP=y
    > CONFIG_MLX5_EN_NVMEOTCP=y

    # build & install the kernel
    make -j$(nproc)
    sudo make -j$(nproc) modules_install
    sudo make -j$(nproc) install
    sudo sync
    echo "Reboot and select kernel:" $(make kernelrelease)"

After running these commands, an extra kernel will be added to the list of kernel in the GRUB boot menu.
The name of this new entry will be printed by the command above. It should be **`6.7.0-rc8-rx-offload`**.
Make sure you are not using MOFED for the mlx5 drivers.

You must now reboot the system and select the new kernel in GRUB boot menu.

# Enablement

We will assume that we have a ConnectX7 NIC connected and use it via the interface named **ens1f0np0** (`$iface`).
Make sure to update the commands below with your own interface name.

## mlx driver
    # Discover NIC PCI address
    lspci -d 15b3:

    # Discover NIC's interface name
    ls -1 /sys/bus/pci/devices/0000:{PCI_ADDRESS}/net/

    iface=ens1f0np0
    sudo ethtool --set-priv-flags $iface rx_cqe_compress off
    # NIC interface number
    idx=$(ip a show $iface | perl -nE 'say $1 if /^(\d+):/')
    # go back to the linux git repo
    cd nvme-offload-rx-purestorage
    # Check that kernel is able to activate offload, "hw" should be equal to 3. Example of output: {'active': 0, 'hw': 3, 'ifindex': YOUR_INTERFACE_INDEX}
    sudo ./tools/net/ynl/cli.py --spec ./Documentation/netlink/specs/ulp_ddp.yaml --do caps-get --json '{"ifindex": $idx}'

    # enable offload capability on the device
    sudo ./tools/net/ynl/cli.py --spec ./Documentation/netlink/specs/ulp_ddp.yaml --do caps-set --json '{"ifindex": '$idx', "wanted":3, "wanted_mask":3}'

The last command should simply print back `{"wanted":3, "active":3, ...}`.
    
## nvme-tcp driver

Make sure no nvme-tcp drives are connected, then reload the driver with the following parameter:

    sudo modprobe -r nvme-tcp
    sudo modprobe nvme-tcp ddp_offload=1
    # Check its state, should be: "Y"
    cat /sys/module/nvme_tcp/parameters/ddp_offload
    > Y

# Best performance configuration

This whole section is optional but highly recommended.
These instructions are also valid for regular non-offloaded kernels.

The point of these optimizations is to align the different stacks (userspace, block layer, nvme, network driver) so that all the work done on one CPU stays on that CPU. This avoids costly context switches and CPU migrations.

## NUMA node

For best performance, your NIC should be physically connected to your system on NUMA node 0.
You can check the current NUMA node with `mst status -v`:

    # mst status -v | grep $iface
    ConnectX7(rev:0)        NA       2b:00.0   mlx5_2          net-ens1f0np0                           0 (<=== NUMA 0)

The NUMA node assigned to you NIC is a result of which PCI slot it is plugged in.

## Number of queues

The number of the NIC combined queues, and nvme-tcp queue should be less or equal to the number of CPU in NUMA node 0.

You can use `lscpu` to see your system CPU topology.
For example, on a test system:

```
root@swx-mtvr-stor10:~# lscpu | grep NUMA
NUMA node(s):                       2
NUMA node0 CPU(s):                  0-23,48-71
NUMA node1 CPU(s):                  24-47,72-95
```

For the above case, using up to 23 queues will yield the best performance, with diminishing returns.
Let's use 8 for this example.

    # set NIC combined queue
    sudo ethtool -L $iface combined 8
    # check current settings
    sudo ethtool -l $iface

# Usage
## Connecting the drive

You can now connect the nvme-tcp drive. If the nvme-tcp module was loaded with `ddp_offload=1` and the mlx driver has the offload capabilities set, connecting any new drive will use the offload. We use 8 IO queues in this example (see the notes regarding the number of queues in the previous section).

    sudo nvme connect -t tcp -a 33.1.1.2 -s 4420 -n testnqn0 --data-digest --nr-io-queues 8

You can check if offload was successfully setup for the drive by looking at the ULP DDP statistics:

```
# go to linux repo
cd linux
sudo ./tools/net/ynl/cli.py --spec ./Documentation/netlink/specs/ulp_ddp.yaml --do stats-get --json '{"ifindex": '$idx'}'
{'ifindex': 27,
 'rx-nvme-tcp-bytes': 791432,
 'rx-nvme-tcp-drop': 0,
 'rx-nvme-tcp-packets': 553, <=== packets successfully offloaded
 'rx-nvme-tcp-resync': 0,
 'rx-nvme-tcp-setup': 9,
 'rx-nvme-tcp-setup-fail': 0,
 'rx-nvme-tcp-sk-add': 8,  <=== 8 queues
 'rx-nvme-tcp-sk-add-fail': 0, <=== no failures
 'rx-nvme-tcp-sk-del': 0,
 'rx-nvme-tcp-teardown': 9}
```

If you get any errors regarding the interface, make sure the interface index (`$idx`) is correct. This index will change at each reboot and each time the mlx drivers are reloaded.

## Running test IO

We can use `fio` to simulate some traffic. Make sure the path to the nvme drive matches your system.
In this example we used 8 queues, consequently we use 8 jobs pinned to CPU 0-7.
The command will issue 512k read IOs at random offsets with a queue depth of 128 (concurrent reads) from each of the 8 first CPUs.

```
fio --cpus_allowed_policy=split --cpus_allowed=0-7 --numjobs=8 \
    --group_reporting --rw=randread --bs=512k  --iodepth=128 --runtime=300 \
    --time_based --ramp_time=0 --loops=1 --ioengine=libaio \
    --direct=1 --invalidate=1 --randrepeat=1 --norandommap --exitall \
    --name task_test --filename /dev/nvme0n1
```
