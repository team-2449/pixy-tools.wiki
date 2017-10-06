## Set Up OS
1. Download latest Ubuntu Server image from the [Armbian Website](https://www.armbian.com/orange-pi-one/)
2. * Windows: Format your MicroSD card using [SDFormatter](https://www.sdcard.org/downloads/formatter_4/)
   * Linux: Delete all partitions from your MicroSD card using `gparted` or `fdisk`
3. * Windows: Write the Ubuntu Server image using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/)
   * Linux: Write the Ubuntu Server image using `dd`
4. Login to the Orange Pi using a monitor and keyboard, or through ssh.
     * Username: `root`
     * Password: `1234`
5. Set up your user account using a username and password of your choice.  Be sure to write these down so you don't lose them.
6. `reboot`

## Set Up Networking
1. Install avahi using `sudo apt install avahi-daemon`
2. Edit your hosts file using 'sudo nano /etc/hosts'
3. Add a new line at the bottom reading `127.0.0.1 pixyserver`
4. Save and close the file by pressing `Ctrl^X` then `Y` then `Enter`
5. Edit your hostname file using `sudo nano /etc/hostname'
6. Delete the first line and type `pixyserver`
7. Save and close the file by pressing `Ctrl^X` then `Y` then `Enter`
8. `reboot`

##Set up LibPixyUSB
[Setting up LibPixyUSB](https://github.com/team-2449/pixy-tools/wiki/Installing-LibPixyUSB)