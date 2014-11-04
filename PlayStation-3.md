[A great source to reference](http://www.psdevwiki.com/ps3/Main_Page)

## Downgrade to 3.55 OFW

The first step to jailbreak the PS3 is to somehow return it to 3.55 OFW, the last PS3 firmware version which can be used with firmware (don't worry, custom firmware will still give you all the features of 4.60). This is not an easy task, so you have several options:

1. **Buy a used 3.55OFW or Custom Firmware PS3 from eBay.** These cost around $150-200. If you're totally new to the PS3, this is what we recommend.
2. If you have a hackable PS3, you can use a hardware flasher to downgrade to 3.55 OFW. Downside is that this requires soldering.
3. If you happen to have an unhackable Super Slim (4K) or Slim PS3, you can still use a Cobra Optical Drive Emulator (ODE), though it doesn't support 4.65 OFW. You just unscrew the Blu-ray drive, and pop the Cobra ODE in, no soldering required. Costs about $80 though.

## Install Custom Firmware

## Install Homebrew Packages

PS3 Custom Firmwares have a convenient Homebrew package manager, using the `.PKG` format.

1. Send a `.PKG` file through some kind of means... (need to look it up)
2. Go to the **Games** section on the XMB Home.
3. Select the Homebrew Management entry (might be named differently)
4. Select Install `.PKG` file, and choose the installer you want to use.
5. Follow the installation instructions. The homebrew program will be installed.

## Save and Open Game Backups

Now that 1TB 2.5" hard drives cost only $60, it's a good idea to back up your fragile Blu-rays to the hard drive. You can remove the

There are a variety of different game backup managers, but MultiMAN is what we recommend. Install MultiMAN as a `.PKG` [from here.](http://store.brewology.com/ahomebrew.php?brewid=24)

### Backing up your game with MultiMAN

First, pop in your game disc. 

### MultiMAN FTP

Since the PS3 uses a proprietary filesystem, it can be tremendously difficult to open it using a computer. So why bother? 

The most reliable way to copy games to and from the PS3 is FTP Transfer through gigabit Ethernet, which works at anywhere from 6MB/s (as long as both your PC and PS3 are connected directly with an Ethernet patch cable).

When you start 

### MultiMAN NTFS

> **Note:** I didn't manage to get NTFS formatted drives working, and FAT32 sucks. 

An alternative method is to store your games on an external hard drive. MultiMAN is capable of opening NTFS formatted drives, with the games stored under the `GAMES` or `GAMEZ` folder on the root of the drive.
