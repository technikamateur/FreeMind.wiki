I really recommed using a second server at a different location. It makes your Data/Backup more secure. Your second server (if you need one) should be a Banana Pi or a Raspberry Pi. I recommend using a Banana Pi because he has gigabit ethernet and a SATA connector, which makes it easy to connect SATA drives without any ugly adapters via USB.

## Installation on certain platforms:
### Banana Pi and Banana Pro:
#### Preparation:
If you are using a Banana Pi, you must install the latest version of Bananian. **Don't use your exsisting installation!** If you're new to this topic take a look [here](https://www.bananian.org/download). After your (hopefully successfull) installation, run:

`bananian-config`

and set up a basic configuration for your BPI. You should espically pay attention to *"expand root file system"*.

#### Installation:
Download and extract the latest version of FreeMind as described in *README.md*.
<br>Start setup using:

`bash setup_slave.sh bananapi`

This will install and setup FreeMind for your slave. At the end of the installation, the script will ask for the IP of your master server. Please enter it and enjoy. Dependencies will be installed while running *setup.sh*. If you want to know more, go to *Dependencies* on this page.

#### Warning:
1. FreeMind will decrease the min CPU frequenz from 600MHz to 144MHz in order to reduce the power consumtion. This is very cool (and makes the CPU much cooler xD) but may break your installation.
2. FreeMind will upgrade your exsisting Kernel to 4.4-bananian

### Other Bananas and Oranges:
It should work, but is **not tested**.

### Raspberry Pi:
Raspberry Pi's are **currently not supported**. sorry :(

### A "normal computer":
... is also a good solution but it's much more expensive and will need a lot of energy.
This is **currently not supported**. sorry :(

## Dependencies:
- python3
- sqlite3
- curl
- htop
- sudo
- rsync
- smartmontools
- samba and samba-common
- cpufrequtils
- anacron
Dependencies will be installed while running *setup.sh*. This is for information purposes only.