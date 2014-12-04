> **Note:** If you're only using the PS Vita for eCFW, you might as well buy a PSP: it's just $50 and all PSP units can run custom firmware, are compatible with the majority of PSP games and homebrew, and have significantly longer battery life.  
> The PS Vita's PSP emulator only gives 32MB of RAM anyway, perhaps to deter modders (unlike the PSP-2000, which has 64MB).

## Buying a PS Vita with 3.18

Unfortunately, there is no known method of downgrading a PS Vita. Once it's upgraded, there's no turning back. This means that PS Vita systems on a lower firmware are a precious and dwindling commodity. 

The best method of finding a PS Vita with firmware 3.18 is to go on eBay or Craigslist and ask sellers about it. Generally, if the PS Vita is on sale, you can probably bet that they haven't been touched in a while.

Alternatively, you could try and purchase a PS Vita TV box. It's not portable, but it costs only $100. The PS Vita TV shipped with an exploitable firmware, 3.20, though newer production releases have probably since been updated.

## Step 1: Linking the PS Vita to a PSN account

If you haven't signed into a PSN account on the PS Vita, you will need to do it in a special way that prevents the Vita from being updated.

1. Reset your Vita. Go to `Settings -> Format`, and tap `Restore the PS Vita System`.
2. The Vita will format all data, and upon restart, will prompt you to enter your login information.
3. Once setup is complete, your PS Vita has been *linked* to your account. However, it has not been *activated* yet, so do not sign in *yet.*
4. To complete the activation process, you will need to use a PS3 to load a game onto the Vita. Go to the **Loading PSN Content** section to purchase an exploited PSP Game, and use the OpenCMA trick to load it. 

[Wololo Forums: The Zett - Activating a PS Vita on lower firmware](http://wololo.net/talk/viewtopic.php?p=369879)

## Step 2: Anti-Update Protection

Using a PS Vita on a lower firmware is an exercise in frustration. For one, the PS Vita will no longer be able to connect to PSN, so a PS3 is required to transfer PSP and PS Vita games. Also, PS Vita games that require newer firmware will no longer work.

* Enable `Settings -> Airplane Mode` on your PS Vita. This prevents it from unexpectedly accessing the internet.
* Go to `Settings -> Auto-Start Settings` and disable `Download Update File for System Software` and `Update Online Status for PSN`.
* You must use OpenCMA or QCMA to transfer data to your PS Vita. Do not use the unpatched Sony CMA with the Vita.
* If you must let your PS Vita access the internet, make sure to enable the [VitaUpdateBlocker.](https://github.com/iAmGhost/VitaUpdateBlocker/) This is a proxy for your computer that prevents the Vita from accessing PSN update servers.

## Step 3: Install and set up QCMA

> **Warning:** Do not install QCMA and OpenCMA at the same time! Stick to one. We recommend QCMA.

**QCMA** is an Open Source "Content Manager Assistant" (CMA) for the PS Vita. It supports all firmwares, and has an "offline mode" to prevent the PS Vita from being updated. Works with Windows, Linux, and Mac OS X.

You can even use it to transfer and install [unencrypted PS Vita Demo Games](http://hackinformer.com/forum/showthread.php?tid=142) and apps (3.18 only).

1. Install QCMA.
2. In the **Folder Settings**, choose the music/video/application folders that will be synced to the PS Vita. We recommend creating a special "PS Vita" folder for CMA.
3. Click the **Other** tab to enter the **Advanced Settings**. Ensure that **Offline Mode** is enabled.
4. Make sure that **CMA Protocol Version** is set to `FW 3.10`, so QCMA can work with 3.18.
5. Place any media (music, videos, apps, savedata, packages) that you want on your PS Vita into the CMA folders.
6. Right-click the QCMA icon in the taskbar, and click **Refresh Database**, so QCMA can detect your files.
7. Connect your PS Vita using the USB cable. QCMA should detect the PS Vita.
8. Open the PS Vita, tap **Content Manager**, and follow the instructions to start syncing data.

Make sure that you are comfortable using QCMA before proceeding. It will be very important later on.

* [Wololo Forums - QCMA Thread](http://wololo.net/talk/viewtopic.php?f=54&t=34677)

## Step 4: Loading an Exploited Game

> **Note:** PS Vita systems on Firmware 3.18 can no longer download content from PSN. Do not connect it to the internet, unless you have the [VitaUpdateBlocker](https://github.com/iAmGhost/VitaUpdateBlocker/) set up.

The hard part is to install an exploited PSP game. Unfortunately, this means you will have to purchase and download it through PSN, and use a very specific method to prevent your PS Vita from being updated.

You will need a PS3 to transfer encrypted data (PS Vita games, PSP games) to the PS Vita, if it is using a lower version (3.18 or such). If you don't have one, borrow one from a friend, and create a new user for it. **No modifications to the PS3 are necessary**, just do the OpenCMA trick on a PC and you're ready to go.

> **Note:** Do not attempt to use a **custom firmware PS3** with PSN. If you get banned for using homebrew, your entire account will be forfeited without appeal. Even your PS Vita will get hardware banned. But if you really want to take the risk, install [PSNPatch to spoof your version](http://www.ps3news.com/ps3-hacks-jailbreak/psnpatch-v4-66-01-ps3-app-by-kw-via-kokotonix-for-cfw-is-updated/))

### PS Vita + PS3 + OpenCMA Trick

> **Note:** Make sure to make a new user on the PS3 with your PSN account registered to it, and your PS Vita/PSP game downloaded before proceeding.

This method connects the PS Vita to a PC using the modded OpenCMA/QCMA, and then tricks it into connecting to a PS3 without asking for updates. You can use this method to transfer any kind of content to your PS Vita, as long as your current firmware supports it.

1. Install OpenCMA or QCMA.
2. Turn on Airplane Mode on your Vita and reboot it.
3. Connect your Vita to PC using the CMA app on the Vita.
4. Once it's connected, remove the USB cable from the PC. The Vita will show an error. DO NOT press OK. 
5. Connect the Vita to the PS3 (while no apps are running) and THEN hit OK on the Vita's error. 
6. Hit 'connect to PS3' -> 'via USB' on the Vita's CMA screen.

---

* [Reddit /r/vitahacks - PS3 PS Vita Game Transfer Method](http://www.reddit.com/r/vitahacks/comments/2nvn6g/ps3_transfer/cmht00x)
* [Wololo Forums - PS Vita OpenCMA Trick](http://wololo.net/talk/viewtopic.php?f=64&t=36947#p332107)
* [Wololo](http://wololo.net/talk/viewtopic.php?f=52&t=40544)
* [Wololo - PS Vita 3.18 PS3 Transfer](http://wololo.net/talk/viewtopic.php?f=23&t=40113) 

### Installing TN-V Custom Firmware on 3.18

After you have the PSP game installed, [follow these instructions to install TN-V Custom Firmware.](http://www.1998adam8991.com/blog/2014/tn-v10writteninstallation)

* [Reddit /r/VitaHacks - How to install 3.18 TN-V](http://www.reddit.com/r/vitahacks/comments/2it11z/damn_totally_overwhelmed_by_the_process_of/cl5j547)

## eCFW Usage

### Installing Homebrew

Homebrew on the PS Vita must be installed through a very special method, by sideloading it from the CMA through the exploit savedata.

[Follow these instructions](http://wololo.net/2013/12/18/tn-v4-how-to-install-homebrews-installment-1-of-3/) from Wololo to install Homebrew.

This is because the PS Vita no longer allows direct access to the memory card. Also, the PSP homebrew has to be converted into FBOOT format by the eCFW to run correctly.

### Vita FTP

> **Note:** Unfortunately, the actual PSP apps and homebrew cannot be transferred using FTP, since the eCFW has to convert them to FBOOT format.

One of the most useful mods for the eCFW is the FTP Transfer app. This makes it easy to transfer emulator games, generic files, and PSP ISO/CSO games. No more slow and clunky CMA transfers.

[Follow this guide to install it.](http://www.guidingtech.com/33450/transfer-emulator-games-ps-vita/)

## Other Tips

### PSP Emulator Special Features

The PS Vita's PSP Emulator can use Bilinear Filtering to reduce the pixellated fuzziness that appears on the upscaled PSP.

1. Open a PSP game on the Vita.
2. Hold the **PS Button** for two seconds. A menu will appear.
3. Tap **Settings**.
4. Enable **Bilinear Filtering**.
  * You can also enable the **Color Space** option to make the colors more vivid on the Vita's OLED screen.
5. You can also assign buttons to the unused right analog stick, or even the touchscreen, if need be.

### Using the 3.18 Package Installer

Apparently, in 3.18 there is a [secret `.PKG` installer](http://wololo.net/2014/09/12/skfu-releases-%E2%98%85-package-installer-unlock-on-the-retail-ps-vita/) hidden in the email to install [unencrypted PS Vita demos and apps.](http://hackinformer.com/forum/showthread.php?tid=142) However, this will not work for PSP demos or full PS Vita or PSP games, since those are encrypted.

Here's [a long list of demos](http://wololo.net/talk/viewtopic.php?f=50&t=38342) (mostly rare exclusives to the Japanese PSN Store) that you can install. Just use QCMA to transfer them.

### 3.18 PS1 Exploit

The PS Vita has an extra PSOne emulator that you can use to play most PSOne games at full speed. You will need to buy a certain PSOne game from the Playstation Network, and transfer it to your Vita.

* [Wololo - How to use the 3.18 PS1 Exploit](http://wololo.net/2014/09/14/how-to-using-the-ps1-exploit/)

## Native Exploits

Currently, Native PS Vita exploits have been discovered, but they have not yet been released to the public.

### Bubble Exploit

The "Bubble" exploit allows the PSP XMB and PSP/PS1 games to be directly loaded from the storage (instead of within a PSP savegame), using native webkit exploits. It is the most exciting development of recent times, and is still under heavy development. Watch out for a release soon.

* [Wololo](http://wololo.net/2014/11/25/latest-update-and-status-of-the-vita-bubble-hack/)

### Webkit Exploit

The Webkit native exploit has the ability to put special bubbles on the PS Vita. Unfortunately, no complete method has been released as of yet, and you must be on a firmware lower than 3.30.

* [Native PS Vita hack Proof-of-Concept](http://www.1998adam8991.com/blog/2014/native-ps-vita-hack-proof-of-concept)

## Sources

* [Wololo - Lower PS Vita Firmwares for Dummies](http://wololo.net/2013/04/17/lower-ps-vita-firmwares-for-dummies/)