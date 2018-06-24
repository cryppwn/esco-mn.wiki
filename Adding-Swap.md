Swap space is a portion of your disk space that is allocated to be used for when you exceed your memory limits. This may happen when running multiple MNs on the same VPS. 

Essentially swap acts as a virtual memory buffer on top of your physical memory usage and stops processes from crashing if you run out of physical memory.

Depending on your VPS provider, your VPS may or may not already have swap enabled on the VPS.

A lot of this guide was taken from the DigitalOcean guide [here](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04#create-a-swap-file).

## Checking Existing Swap
To check if you have swap already enabled on your VPS, run the `free -h` command.
```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           1.9G        1.3G        109M        1.0M        440M        323M
Swap:            0B          0B          0B
```

In this case, swap is not enabled on your VPS.

## Checking Available Disk Space
There are many different opinions on how much swap should be enabled. My general rule is to have 2x your physical memory. So, if your VPS has 1GB physical memory, enable 2GB of swap. Remember this uses up hard disk space, so make sure you have enough free space with the `df -h` command

```
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            943M     0  943M   0% /dev
tmpfs           191M  1.1M  190M   1% /run
/dev/sda1        62G   11G   52G  17% /
tmpfs           954M     0  954M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           954M     0  954M   0% /sys/fs/cgroup
/dev/sda15      105M  3.4M  102M   4% /boot/efi
/dev/sdb1       3.9G   16M  3.7G   1% /mnt
tmpfs           191M     0  191M   0% /run/user/1000
```

In the above example, I have a 62GB hard drive with my "root" partition `/` mounted on `/dev/sda1` and 52GB of free space left on the hard drive. 

You may have different disk setups or mount points, but the important part is that you need to create your swap file on a disk that has enough free space. If you have a VPS with multiple disks with enough space, I suggest using whichever disk is the fastest, such as an SSD.

## Create Swap File
I have a VPS with 2GB of memory which I am running 6 masternodes on and finally hitting the max memory requirements. So, I am creating a 4GB swap file. Use the `fallocate` command to create create a single swap file of the correct size. 

```
sudo fallocate --length 4G /swapfile
```

Verify the correct amount of space was reserved:

```
$ ls -lh /swapfile
-rw-r--r-- 1 root root 4.0G Jun 24 18:15 /swapfile
```

## Enabling the Swap File
Now that we have a file of the correct size available, we need to actually turn this into swap space.

First, we need to lock down the permissions of the file so that only the users with root privileges can read the contents. This prevents normal users from being able to access the file, which would have significant security implications.

Make the file only accessible to `root` by typing:

```
$ sudo chmod 600 /swapfile
```

Verify the permissions changed:

```
$ ls -lh /swapfile
-rw------- 1 root root 4.0G Jun 24 18:15 /swapfile
```

As you can see, only the root user has the read and write flags enabled. 

We can now mark the file as swap space by typing:

```
$ sudo mkswap /swapfile
Setting up swapspace version 1, size = 4 GiB (4294963200 bytes)
no label, UUID=23b68e9d-acf2-4bf3-bfcc-94e73c3b92c2
```

After marking the file, we can enable the swap file, allowing our system to start utilizing it:

```
$ sudo swapon /swapfile
```

Verify the swap is available by using `free -h` again.

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           1.9G        1.3G         97M        1.0M        450M        322M
Swap:          4.0G          0B        4.0G 
```

## Make the Swap File Permanent
Our recent changes have enabled the swap file for the current session. However, if we reboot, the server will not retain the swap settings automatically. We can change this by adding the swap file to our `/etc/fstab` file.

Back up the `/etc/fstab` file in case anything goes wrong:

```
$ sudo cp /etc/fstab /etc/fstab.bak
```

You can add the swap file information to the end of your `/etc/fstab` file by typing:

```
$ echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

/swapfile none swap sw 0 0
```

## Tweaking swap settings
There are some swap settings that can be tweaked to change the way swap performs on your system. These are documented in the [DigitalOcean guide](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04#tweak-your-swap-settings). 

Currently, I have left them at defaults, but if there are any changes that affect MN performance, I will update those settings here. 