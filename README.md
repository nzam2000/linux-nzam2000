# linux-nzam2000

Yocto linux build currently targeting the Beaglebone Black.

## Setup

- `repo init -u https://github.com/nzam2000/linux-nzam2000 -b wrynose`
- `repo sync`
- `source init-build-env`

## Build

- `DISTRO="nzam2000" MACHINE="beaglebone" bitbake core-image-minimal`
	- In the case of an AppArmor permission error, run the following command: `echo 0 | sudo tee /proc/sys/kernel/apparmor_restrict_unprivileged_userns`
