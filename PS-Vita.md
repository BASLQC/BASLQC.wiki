[Reddit /r/VitaHacks - Full Explanation about how Vita Hacking works](http://www.reddit.com/r/vitahacks/comments/2mxtzq/new_to_vita_hacking_just_got_a_2nd_hand_vita_with/cm8nbfn)

If you are on a lower firmware, weigh your options, you might want to [update](http://wololo.net/talk/viewtopic.php?t=23013) to [3.18.](http://wololo.net/talk/viewtopic.php?f=65&t=23013) Unless it is a very early firmware, of course.

## Sections

> **Note:** An official firmware PS3 is *required* to install encrypted content from PSN (such as PS Vita Games, PSP games, etc.). You can find a used one for around $100 on eBay.

* [[PS Vita 3.18 Homebrew]] - Once you've obtained a PS Vita with FW 3.18, you can unlock the full power of the PSP Emulator with TN-V custom firmware. This version will even support PS Vita Native Exploits, such as the Webkit usermode exploit and the "Custom Bubbles".
* [[PS Vita TV 3.20 Homebrew]] - The PS Vita TV shipped with 3.20, it is just as exploitable as 3.18 and has a great firmware selection.

## Buying a PS Vita with 3.18

> **Note:** If you're only using the PS Vita for eCFW, you've got a difficult road ahead of you. You might as well buy a PSP: all PSP units can run custom firmware, are compatible with the majority of PSP games and homebrew, and have significantly longer battery life.

Unfortunately, there is no known method of downgrading a PS Vita. Once it's upgraded, there's no turning back. This means that PS Vita systems on a lower firmware are a precious and dwindling commodity. 

The best method of finding a PS Vita with firmware 3.18 is to go on eBay or Craigslist and ask sellers about it. Generally, if the PS Vita is on sale, you can probably bet that they haven't been touched in a while.

Alternatively, you could try and purchase a PS Vita TV box. It's not portable, but it costs only $100. The PS Vita TV shipped with an exploitable firmware, 3.20, though newer production releases are probably updated.

### Linking the PS Vita to a PSN account

If you haven't signed into a PSN account on the PS Vita, you will need to do it in a special way that prevents the Vita from being updated.

1. Reset your Vita. Go to `Settings -> Format`, and tap `Restore the PS Vita System`.
2. The Vita will format all data, and upon restart, will prompt you to enter your login information.
3. Once setup is complete, your PS Vita has been *linked* to your account. However, it has not been *activated* yet, so do not sign in *yet.*
4. To complete the activation process, you will need to use a PS3 to load a game onto the Vita. Go to the **Loading PSN Content** section to purchase an exploited PSP Game, and use the OpenCMA trick to load it. 

[Wololo Forums: The Zett - Activating a PS Vita on lower firmware](http://wololo.net/talk/viewtopic.php?p=369879)

### Anti-Update Protection

Using a PS Vita on a lower firmware is an exercise in frustration. For one, the PS Vita will no longer be able to connect to PSN, so a PS3 is required to transfer PSP and PS Vita games. Also, PS Vita games that require newer firmware will no longer work.

* Enable `Settings -> Airplane Mode` on your PS Vita. This prevents it from unexpectedly accessing the internet.
* Go to `Settings -> Auto-Start Settings` and disable `Download Update File for System Software` and `Update Online Status for PSN`.
* You must use OpenCMA or QCMA to transfer data to your PS Vita. Do not use the unpatched Sony CMA with the Vita.
* If you must let your PS Vita access the internet, make sure to enable the [VitaUpdateBlocker.](https://github.com/iAmGhost/VitaUpdateBlocker/) This is a proxy for your computer that prevents the Vita from accessing PSN update servers.

## Using (a lower firmware) PS Vita

[Full Guide for Dummies](http://wololo.net/2013/04/17/lower-ps-vita-firmwares-for-dummies/)

### QCMA

> **Warning:** Do not install QCMA and OpenCMA at the same time! Stick to one. We recommend QCMA.

Open Source CMA for Vita on lower firmwares. Works with Windows, Linux, and Mac OS X.

You can even use it to transfer and install [unencrypted PS Vita Demo Games](http://hackinformer.com/forum/showthread.php?tid=142) and apps (3.18 only).

* [Wololo Forums - QCMA Thread](http://wololo.net/talk/viewtopic.php?f=54&t=34677)

### Using the 3.18 Package Installer

Apparently, in 3.18 there is a [secret `.PKG` installer](http://wololo.net/2014/09/12/skfu-releases-%E2%98%85-package-installer-unlock-on-the-retail-ps-vita/) hidden in the email to install [unencrypted PS Vita demos and apps.](http://hackinformer.com/forum/showthread.php?tid=142) However, this will not work for PSP demos or full PS Vita or PSP games, since those are encrypted.

Here's [a long list of demos](http://wololo.net/talk/viewtopic.php?f=50&t=38342) (mostly rare exclusives to the Japanese PSN Store) that you can install. Just use QCMA to transfer them.

## Loading an Exploited Game

> **Note:** PS Vita systems on Firmware 3.18 can no longer download content from PSN. Do not connect it to the internet, unless you have the [VitaUpdateBlocker](https://github.com/iAmGhost/VitaUpdateBlocker/) set up.

The hard part is to install an exploited PSP game. Unfortunately, this means you will have to purchase and download it through PSN, and use a very specific method to prevent your PS Vita from being updated.

You will need a PS3 to transfer encrypted data (PS Vita games, PSP games) to the PS Vita, if it is using a lower version (3.18 or such). If you don't have one, borrow one from a friend, and create a new user for it. **No modifications to the PS3 are necessary**, just do the OpenCMA trick on a PC and you're ready to go.

> **Note:** Do not attempt to use a **custom firmware PS3** with PSN. If you get banned for using homebrew, your entire account will be forfeited without appeal. Even your PS Vita will get hardware banned. But if you really want to take the risk, install [PSNPatch to spoof your version](http://www.ps3news.com/ps3-hacks-jailbreak/psnpatch-v4-66-01-ps3-app-by-kw-via-kokotonix-for-cfw-is-updated/))

### PS Vita + PS3 + OpenCMA Trick

> **Note:** Make sure to make a new user on the PS3 with your PSN account registered to it, and your PS Vita/PSP game downloaded before proceeding.

This method connects the PS Vita to a PC using the modded OpenCMA/QCMA, and then tricks it into connecting to a PS3 without asking for updates.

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

### PS Vita TV: Activating with PSN and Downloading Games

Activating the PS Vita TV can be difficult, so here's a method:

* [Using Vitaupdateblocker (For PS Vita TV box, but should also work fine with Vita)](http://wololo.net/talk/viewtopic.php?f=65&t=40302)
  * [YouTube Video](https://www.youtube.com/watch?v=y-2gs8_z5lE)

## Installing PS Vita hacks on 3.18

After you have the PSP game installed, [the installation process is easy street from here.](http://www.1998adam8991.com/blog/2014/tn-v10writteninstallation)

* [Reddit /r/VitaHacks - How to install 3.18 TN-V](http://www.reddit.com/r/vitahacks/comments/2it11z/damn_totally_overwhelmed_by_the_process_of/cl5j547)

## Native Exploits

### Bubble Exploit

The "Bubble" exploit allows the PSP XMB and PSP/PS1 games to be directly loaded from the storage (instead of within a PSP savegame), using native webkit exploits. It is the most exciting development of recent times, and is still under heavy development. Watch out for a release soon.

* [Wololo](http://wololo.net/2014/11/25/latest-update-and-status-of-the-vita-bubble-hack/)

### Webkit Exploit

The Webkit native exploit has the ability to put special bubbles on the PS Vita. Unfortunately, no complete method has been released as of yet, and you must be on a firmware lower than 3.30.

* [Native PS Vita hack Proof-of-Concept](http://www.1998adam8991.com/blog/2014/native-ps-vita-hack-proof-of-concept)