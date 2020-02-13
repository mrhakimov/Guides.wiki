## How to check current swap size
There are two commands to check swap size:
* `free -h`
* `swapon --show`

The default swap size in Ubuntu, for example, is 2 GB.

## Creating the swap file
```bash
sudo fallocate -l 1G /swapfile
```
This command will create 1G of `/swapfile`.

`fallocate` program is the best way to create a file of a preallocated size instantly.

Check whether its created correct size of file or not.
```bash
ls -lh /swapfile
```
Change the file permission to **600** to only accessible by root user.
```bash
sudo chmod 600 /swapfile
```
Convert the file as swap area by running below command.
```bash
sudo mkswap /swapfile
```

Enable the swap file by running below command.
```bash
sudo swapon /swapfile
```

Add newely created swap file into fstab file, so that swap space partition available even after the reboot.
```bash
vi /etc/fstab

   __/swapfile  swap  swap  defaults  0 0__
```