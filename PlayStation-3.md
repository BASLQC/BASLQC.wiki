The PlayStation 3 held one of the most impressive and notorious homebrew development scenes around, filled with illustrious names like Geohot, who smashed through the PS3's encryption algorithm to bring back Linux and homebrew apps.

There are many things you can do with a modded PS3:

* **Save and play game backups** - Your Blu-rays are starting to go bad, and 1TB 2.5" hard drives are just $60, so why not back up your entire library to your hard drive?
  * **Play PS2 Game Backups** - On certain PS3 systems with the Emotion Engine, you can back up your good ol' PS2 games and play them yet again.
* **Emulators** - Using Retroarch, you can emulate every single game console under the 
* **PowerPC Linux** - The PS3 is able to run Linux, though the official capability was removed by Sony (but restored by modders). While the PS3 isn't as impressive as it used to be, once, it's Cell PowerPC processor were used to create supercomputer clusters for the US Air Force.

[A great source to reference](http://www.psdevwiki.com/ps3/Main_Page). We should contribute to the [Homebrew Enabling guide](http://www.psdevwiki.com/ps3/Enabling_Homebrew), though it's more of a "Getting Started with PS3 Homebrew" guide.

## Check your PS3 Model Type

The PS3 was released in a bewildering set of differing variants, so make sure you know what you're running.

[PS3 SKU Models](http://www.eurasia.nu/wiki/index.php/PS3_SKU_Models)

## Downgrade to 3.55 OFW

The first step to jailbreak the PS3 is to somehow return it to 3.55 OFW, the last PS3 firmware version which can be used with homebrew (don't worry, custom firmware will still give you all the features of 4.60). This is not an easy task, so you have several options:

1. **Buy a used 3.55OFW or Custom Firmware PS3 from eBay.** These cost around $150-200. If you're totally new to the PS3, this is what we recommend.
2. If you have a hackable PS3, you **can use a hardware flasher** to downgrade to 3.55 OFW. It's very cheap to do, the only downside is that this requires soldering.
  * [E3 Flasher](http://www.e3-tech.net/e3%20flasher.html)
3. If you happen to have an unhackable Super Slim (4K) or Slim PS3, you can still use a Cobra Optical Drive Emulator (ODE). You just unscrew the Blu-ray drive, and pop the Cobra ODE in, no soldering required. Costs about $80 though.

## Install Custom Firmware

After you've downgraded to 3.55 OFW, you're probably going to want the features of 4.65 OFW back.

Not to worry, though. Modders have developed Custom Firmware (CFW) which provides all the features of the latest OFW, and even adds some extra abilities; but still runs homebrew.

There are two major custom firmware variants: Rebug, and Rogero. Choose the one you prefer.

* [Rebug](https://gbatemp.net/threads/how-to-install-the-latest-rebug-cfw.347855/) - A solid firmware supported by Cobra. Rebug 4.46 is recommended, though Rebug 4.65 is still under development.
* [Rogero](http://www.tortuga-cove.com/forums/viewtopic.php?f=127&t=6053) *(discontinued)* - A custom firmware with loads of handy bundled features. Unfortunately, Rogero has retired from the PS3 scene, and Rogero 4.55 is his last release, so you might want to consider switching to Rebug.

## Upgrade Hard Drive

It is strongly recommended that you upgrade the hard drive to a 500GB or 1TB hard drive early on. These cost just $30-60, and have huge benefits. For an extra performance boost, use a 7500RPM drive, or even an SSD if you can afford it.

> **Warning:** Make sure to back up all data on both drives. The new drive will be reformatted in the process.

* If you are on 3.55 OFW, you can just swap the drives.
  * If you have a **NAND PS3**, the PS3 will format the drive and work immediately.
  * If you have a **NOR PS3**, you will be prompted to insert a USB drive with the 3.55 OFW `PSUPDATE.PUP` file on it.
  * This method does not preserve the data on the old drive, which is hard to extract data from, so make sure to use MultiMan FTP to pull your files.
* If you are on ReBug CFW, [use the modified "HDD Exchange Utility"](http://psx-scene.com/forums/f177/tutorial-how-change-your-ps3-hdd-without-losing-any-data-rebug-cfw-108023/) and [a USB 2.0 SATA Enclosure](amazon.com/dp/B00E362W9O/) to copy data to the drive (which might take a few hours, depending on drive size).
  * After the copy has completed, just swap drives and the PS3 should work normally, with all your files intact. Unfortunately, trophies cannot be copied.

## Avoid PSN Bans

After you've installed custom firmware, DO NOT CONNECT TO PSN. Your console will get permanently banned. Do not even connect to the internet (until you install protection).

> **Note:** There is no guaranteed method of avoiding bans with custom firmware. On the other hand, $80 [Optical Drive Emulators](http://www.ps3hax.net/2014/02/editorial-banned-ps3-users-most-common-questions-answered/) are the end all and be all for PS3 haxx, since it is indistinguishable from a normal Blu-ray drive.
There are ways to lay low (so you can still access PSN in the future). Use [PSNinja](http://consolecrunch.com/threads/psninja-v4-0-download.5155/) to keep your PS3 under the radar from PSN checks. 

Also, PSN cannot tell the difference between a game backup and a real PSN downloaded game, so if you take precautions, you should still be able to play multiplayer.

[Source: Se7ensins - How to unban/prevent banning on PSN](http://www.se7ensins.com/forums/threads/how-to-unban-prevent-banning-on-psn.1118179/)

### Avoid PSN Bans while Playing Games

[GBATemp - Safely Access PSN on the PS3, and change CID](https://gbatemp.net/threads/tutorial-for-safely-psn-access-on-ps3-cfw-unban.350243/)

### Install new PSN ID

> **Warning:** If you are a cheater, please don't bother getting a new ID, you'll just get banned again and reduce these supply of these precious numbers.

If you inadvertently got banned, you can install a pristine PSN ID from another PS3. 

Extract it from a broken motherboard, or buy one from these [These guys](http://ps3-console-id.enjin.com/), who sell PSN IDs for around $30-35. 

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

First, pop in your game disc...

### BD-Mirror/Black Screen Games

Some games will fail to run with MultiMan, and thus display a "black screen". 

You must use the [BD-Mirror method](http://wiki.gbatemp.net/wiki/Black_screen_games) to run these. You must also run these games off of a FAT32 USB drive, since the BD-Mirror method uses an entire drive to emulate a Blu-ray drivre, and internal HDD cannot be unmounted.

### MultiMAN FTP

Since the PS3 uses a proprietary filesystem, it can be tremendously difficult to open it using a computer. So why bother? 

The most reliable way to copy games to and from the PS3 is FTP Transfer through gigabit Ethernet, which works at anywhere from 6MB/s (as long as both your PC and PS3 are connected directly with an Ethernet patch cable).

When you start 

### MultiMAN NTFS

> **Note:** I didn't manage to get NTFS formatted drives working, and FAT32 sucks. 

An alternative method is to store your games on an external hard drive. MultiMAN is capable of opening NTFS formatted drives, with the games stored under the `GAMES` or `GAMEZ` folder on the root of the drive.

### FAT32 Game

Some games require an external drive to run, requiring the custom firmware to use the BD-Mirror method to access. This mounts the entire drive as a simulated Blu-ray drive; and you cannot unmount the internal hard drive.

Since FAT32 has a filesize restriction of 4GB, you will have to split up any large files.

1. First, extract the game out of `.rar`, `.7z`, or even `.iso` if that's what it uses. 
2. Run the [Minisplit](http://psx-scene.com/forums/content/release-minisplit-cross-platform-ps3-file-splitter-joiner-3586/), cross-platform (Java) app. Set it to **Split**.
3. Select the folder of the extracted game folder, which has a filename that usually begins with `B`.
4. Click **Search for Files**. The app will automatically split any files in the folder that are larger than 4GB.
5. Copy the folder to the `usb0://GAMES/` folder on the root of your USB drive.
6. If you ever need to merge the files together again, copy the entire game folder back to your computer, set the option to **Join**, choose the game's folder, and press **Search for Files** to automatically find and join the split files.
  * Do not merge the files on the FAT32 USB drive. Data loss will occur.

## PS2 Games

You can play PS2 Games on the PS3, but only the first few PS3s have native support, and the rest have to rely on emulators.

You might as well just buy a PS2 for $20, or use PCSX2 to emulate on your PC.

### Fat PS3 Systems with Emotion Engine

The first few Fat PS3 systems came with the exact same Emotion Engine chip from the PS2, so no emulation is required. Sadly, Sony removed this chip to cut costs early on, so only a few systems are compatible.

### PS2 Classics Emulator

Sony invented a new PS2 Classics Emulator to allow newer PS3s to play PS2 games, without the Emotion Engine. However, emulation has it's issues, and only the most popular PS2 games have full support. Check the list to see if your game is supported.

* If you have PS2 Game discs, [follow this QJ guide](http://www.qj.net/ps3/hacks-and-exploits/qj-how-to-how-to-make-your-own-ps2-classics-on-cfw-ps3.html) to get PS2 games running on your Slim PS3.
* If you have PS2 Game ISOs, [follow this guide](http://psx-scene.com/forums/content/guide-convert-any-ps2-iso-ps2-classic-captaincps-x-3130/) to convert and digitally sign these PS2 games to run on the PS3.

You need to use [ReactPSN](http://store.brewology.com/ahomebrew.php?brewid=126) to convert your PS2 games to PS2 Classics.

* [Se7enSins Forums - How to play PS2 Games on all PS3 Slim Models](http://www.se7ensins.com/forums/threads/tutorial-how-to-play-ps2-games-on-all-ps3-slim-models.1159103/)

## Rip Blu-Ray Movies

Since your PS3 is probably your only Blu-ray player, you might want to copy over the movies to watch on your tablet, computer, or just from your hard drive. [MultiMan can be used to rip and decrypt Blu-ray discs.](http://www.maxconsole.com/maxcon_forums/threads/272649-quot-Special-quot-FRIENDLY-TUTORIAL-Blu-Ray-Movie-Backup-Playback-on-a-CFW-PS3-via-multiMAN)

## PS Vita Remote Play

### Remote Play on 4.xx

> **Warning** - Firmwares above 4.xx require both the PS3 and the PS Vita to use the same PSN account.  
> This is an extremely dangerous maneuver, since both your PS3 and your PS Vita will be hardware banned if Sony detects that you are running homebrew on the PS3.  
> There might be a way to use CFW to run Remote Play without using PSN accounts. I'd be more surprised if it wasn't possible.

### Remote Play on 3.55

The safest way to use PS Vita Remote Play is to use 3.55 (or some kind of 3.xx custom firmware) on the PS3.

[Instructions here.](http://wololo.net/2014/08/25/how-to-remote-play-ps3-games-to-psvita-using-a-ps3-on-cfw-3-55-by-alexrivera/)

One downside is that 3.55 only has limited support for games that require 3.60 and and up. 

### Remote Play on PS Vita TN-V PSP eCFW

## Translating PS3 Games

It's difficult, but since the DRM is decryptable, it is absolutely possible. Create a translation script, and edit a few files I guess.

[Musou Orichi English Patch](http://psx-scene.com/forums/content/english-patch-musou-orochi-2-ultimate-ps3-dev-white-lord-datehacks-3847/)

I would try and create a translation myself for Steins;Gate Phenogram (which is already translated in [a subbed playthrough](https://www.youtube.com/playlist?list=PLMjWrtftxMTyi8jmrL7Es5Mf-DuZ_XTZa), just needs to be transformed into PS3 version). At least a basic one for the menus. I would also want to attempt a preliminary patch for the PS Vita version (can only be installed using the Package Manager in 3.18 or under), since it is an installable unencrypted package. Though I wonder if the package manager does MD5SUM checking...

## Sources

* [PSDevWiki - Playstation 3](http://www.psdevwiki.com/ps3/Main_Page)