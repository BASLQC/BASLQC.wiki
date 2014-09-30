## Linksys WRT54G/GS/GL Series

* Type: Wireless-B, Wireless-G, Wireless-G SuperSpeed

The popular, cheap, embedded Linux router that started it all. It was the most common one during the dawn of the first wireless networks, and had the longest lifespan of any series.

DD-WRT and OpenWRT are based on source code from this very router.

### WRT54GS v1.1

> **Note:** You may need to [apply a CFE.bin patch](http://www.dd-wrt.com/phpBB2/viewtopic.php?p=230155#230155), or else the router will brick upon hard reset. See [this thread](http://www.dd-wrt.com/phpBB2/viewtopic.php?t=45024) for more info.

1. First, update your router to the latest Linksys firmware, [v4.71.4](http://db.tt/r70dlc9D) .
2. Next, [follow this wiki guide](http://www.dd-wrt.com/wiki/index.php/Linksys_WRT54GS_v1.1) to install the Mini version of DD-WRT. Whatever the guide says; DO NOT PRESS THE RESET BUTTON.
3. After installing the Mini version, you will need to use a hex editor to [patch the router firmware,](http://www.dd-wrt.com/phpBB2/viewtopic.php?t=143775), so that it doesn't get inadvertently bricked upon pressing the reset button!
  * If your router gets bricked, you will need [a JTAG tool to fix it.](http://www.tiaowiki.com/w/Debrick_Routers_Using_JTAG_Cable)
3. After the Mini version of DD-WRT has been installed and patched, you can install the full featured version, [`dd-wrt.v24-14853_NEWD_big.bin`](ftp://ftp.dd-wrt.com/others/eko/V24_TNG/svn14853/dd-wrt.v24-14853_NEWD_big.bin).

## ASUS RT-N66U

* Type: bg, Wireless-N 100

The spiritual successor to the WRT54GS series. After Linksys began to lock down it's newer Wireless-N routers, ASUS simply partnered up with DD-WRT to make their router firmware. Not only did this save ASUS tons of money on development costs, it created a router that was open-source by design.

## ASUS RT-AC66U

* Type: bgn, Wireless-AC

An old dog with new tricks. This router supports Wireless-AC, a faster WiFi standard. However, it will take a while for the market to bring in Wireless-AC devices to market, so hold off on this one for a while.