<img src="http://i.imgur.com/EJor9zT.jpg" alt="ThinkPad T22" height="350" width="300"> 

The [ThinkPad T22](http://www.thinkwiki.org/wiki/Category:T22) is a Pentium III, 256MB RAM laptop released in 2002.

It's a luxurious 14" workstation, with some lucky models holding an insane display resolution at 1400x1050. Although it's not an IPS Flexview display, this was one of the best TN panels around in the 2000s, and is still a pleasure to look at today. Though the 1024x768 is just like any generic TN panel.

If you're looking to play good ol' Windows games or DOS games in their original environment, this laptop offers a great graphics card for the era (S3 Savage IX8), an amazing 1400x1050 screen (if equipped) unrivaled by anything until the Flexview ThinkPads, and great driver support.

## Tips

* While the screen might seem a little red or blotchy at first glance, let it run for a while and see if it gets better. For the most part, the screen should still work just fine.
* [Windows XP FLP](https://github.com/BASLQC/BASLQC/wiki/Windows-XP-FLP) or Lubuntu is recommended for this machine.
  * When it's finished installing, log in, right-click the Desktop and click Properties, then Settings. You can increase the screen resolution to 1400x1050, since Windows XP comes with a driver for the S3 SavageIX8. 
* You might also want to add another 256MB stick of RAM, the maximum is 512MB.
* Since this computer doesn't come with built-in Wifi, add a PCMCIA WiFi card, which are a dime a dozen on eBay. You probably don't want to use a USB WiFi card, since it will take up your only USB slot, and they're not well supported on Win9x. 

## Windows Drivers

This computer is well supported out-of-the-box by Linux and Windows, but a few extra drivers are recommended.

* [System Utilities File Matrix](http://support.lenovo.com/us/en/documents/ht036092?tabName=Solutions) - The comprehensive list of recommended drivers.
  * [Power Management Driver](http://support.lenovo.com/us/en/docs/DS000834)
  * [TrackPoint Driver](http://support.lenovo.com/us/en/downloads/ds013689) - [Windows 98](http://support.lenovo.com/us/en/docs/DS001086)
  * [Hotkey Drivers](https://support.lenovo.com/us/en/downloads/migr-38953)
  * [PC Card Drivers (DOS)](http://support.lenovo.com/us/en/downloads/ds013565) - Specifically meant for the X-Series, which use PCMCIA CD Drives.

## Coreboot/LinuxBIOS

Interestingly, the LinuxBIOS team (now known as Coreboot) managed [to install their open source BIOS](http://marc.info/?l=linux-laptop&m=108256743324298&w=2) on Richard Stallman's [ThinkPad T22.](http://www.coreboot.org/data/misc/t22/index.html) However, [they didn't leave many instructions](http://comments.gmane.org/gmane.linux.bios/6752) on [how to replicate their efforts.](https://www.mail-archive.com/linuxbios@listman.lanl.gov/msg02576.html)

## Sources

* [ThinkWiki - ThinkPad T22](http://www.thinkwiki.org/wiki/Category:T22)