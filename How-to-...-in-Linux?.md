## How to take screenshots in Linux?

### How to take a screenshot?
To take a screenshot of the full screen just use the `Print Screen` button.

To take a screenshot of some part of the screen use `Shift + Print Screen` buttons.

To take a screenshot of the current window use `Alt + Print Screen`.

### How to take a screenshot so that it is saved to the clipboard?
Just add the `Ctrl` button to the combinations described above.

## How to create SWAP space in Linux?

### How to check current swap size
There are two commands to check swap size:
* `free -h`
* `swapon --show`

The default swap size in Ubuntu, for example, is 2 GB.

### Creating the swap file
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

   /swapfile  swap  swap  defaults  0 0
```