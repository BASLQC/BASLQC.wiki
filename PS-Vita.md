If you are on a lower firmware, weigh your options, you might want to [update to 3.18.](http://wololo.net/talk/viewtopic.php?f=65&t=23013) Unless it is a very early firmware, of course.

## Loading an Exploited Game

> **Note:** PS Vita systems on Firmware 3.18 can no longer download content from PSN. Do not connect it to the internet, unless you have the [VitaUpdateBlocker](https://github.com/iAmGhost/VitaUpdateBlocker/) set up.

The hard part is to install an exploited PSP game. Unfortunately, this means you will have to purchase and download it through PSN, and use a very specific method to prevent your PS Vita from being updated.

You will need a PS3 to transfer encrypted data (PS Vita games, PSP games) to the PS Vita, if it is using a lower version (3.18 or such). If you don't have one, borrow one from a friend, and create a new user for it. **No modifications to the PS3 are necessary**, just do the OpenCMA trick on a PC and you're ready to go.

> Do not attempt to use a custom firmware PS3 with PSN. If you get banned for using homebrew, your entire account and your PS Vita will be hardware banned as well... But if you really want to take the risk, install [PSNPatch to spoof your version](http://www.ps3news.com/ps3-hacks-jailbreak/psnpatch-v4-66-01-ps3-app-by-kw-via-kokotonix-for-cfw-is-updated/))

### PS Vita + PS3 + OpenCMA Trick

> **Note:** Make sure to make a new user on the PS3 with your PSN account registered to it, and your PS Vita/PSP game downloaded before proceeding.

This method connects the PS Vita to a PC using OpenCMA, and then tricks it into connecting to a PS3 without asking for updates.

Then, you 

1. Install OpenCMA or QCMA.
2. Turn on Airplane Mode on your Vita and reboot it.
3. Connect your Vita to PC using the CMA app on the Vita.
4. Once it's connected, remove the USB cable from the PC. The Vita will show an error. DO NOT press OK. 
5. Connect the Vita to the PS3 (while no apps are running) and THEN hit OK on the Vita's error. 
6. Hit 'connect to PS3' -> 'via USB' on the Vita's CMA screen.

---

* [Reddit /r/vitahacks - PS3 PS Vita Game Transfer Method](http://www.reddit.com/r/vitahacks/comments/2nvn6g/ps3_transfer/cmht00x)
* [Wololo](http://wololo.net/talk/viewtopic.php?f=52&t=40544)
* [Wololo - PS Vita 3.18 PS3 Transfer](http://wololo.net/talk/viewtopic.php?f=23&t=40113) 

### PS Vita TV: Activating with PSN and Downloading Games

Activating the PS Vita TV can be difficult, so here's a method:

* [Using Vitaupdateblocker (For PS Vita TV box, but should also work fine with Vita)](http://wololo.net/talk/viewtopic.php?f=65&t=40302)
  * [YouTube Video](https://www.youtube.com/watch?v=y-2gs8_z5lE)

## Installing PS Vita hacks on 3.18

After you have the PSP game installed, [the installation process is easy street from here.](http://www.1998adam8991.com/blog/2014/tn-v10writteninstallation)

## Native Exploits

### Bubble Exploit

The "Bubble" exploit allows the PSP XMB and PSP/PS1 games to be directly loaded from the storage (instead of within a PSP savegame), using native webkit exploits. It is the most exciting development of recent times, and is still under heavy development. Watch out for a release soon.

* [Wololo](http://wololo.net/2014/11/25/latest-update-and-status-of-the-vita-bubble-hack/)

### Webkit Exploit

The Webkit native exploit has the ability to put special bubbles on the PS Vita. Unfortunately, no complete method has been released as of yet, and you must be on a firmware lower than 3.30.

* [Native PS Vita hack Proof-of-Concept](http://www.1998adam8991.com/blog/2014/native-ps-vita-hack-proof-of-concept)