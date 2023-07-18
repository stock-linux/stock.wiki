# Installation manual

## Requirements
- A "modern" computer with:
  - 4GB+ of RAM
  - 20GB+ of stockage
  - 2c/4t+ CPU
  - A GPU from 2005+ (Nvidia not supported yet!)
- A LiveCD (gentoo ISO recomended)
- Some level in english
- Intermediate knowledge on Linux installation/partitioning

## Required packages
```
git curl make
```

If you are on Gentoo ISO, these packages are already installed.

## Installing the scripts

Get the install script by downloading it
```
curl -L -o install.sh https://github.com/stock-linux/installer/raw/main/install.sh
```

And run it as root
```
sudo bash install.sh
```

## Installing the system
Now do the install steps by enter the number and pressing `enter`.

## End of the install
Select the "reboot" option and remove your installation media. You should now boot on Stock Linux !