You can choose either to leave your bootloader locked, or unlock it. Choose what's best for you. 

* If you just want stick with the stock SONY ROM, but want the added power of rooted apps. **leave your bootloader locked, just root it.**
* If you want to install CyanogenMod, ParanoidAndroid, or other awesome custom ROMs from XDA, you need to **unlock your bootloader.**

> **Note:** You can only relock your bootloader if you've backed up the `TA.img` file, which contains unique DRM keys that are wiped when the bootloader is unlocked. Don't forget to back up the TA partition, and DO NOT LOSE THAT FILE.

### Rooting

> **Note:** _This rooting method will also back up your unique `TA.img` in the same folder, which contains the DRM keys needed to use Sony's special apps. **DO NOT LOSE THIS FILE.** Back it to two safe places, you will need if you ever want to use Sony's apps again, or relock the bootloader._

[Follow this guide to root.](http://www.xperiablog.net/2014/06/15/root-your-xperia-z2-with-locked-bootloader-guide/) You need a Windows computer with ADB set up to run the batch script; though if you have a Batch to Bash script converter, it should work with Linux/Mac Bash (which has ADB installed) as well.

After rebooting, make sure to enter into the SuperSU app to update the `su` binary. Use the **Normal** method.

You might also want use the [SDFix](https://play.google.com/store/apps/details?id=nextapp.sdfix), which allows apps to access the SDCard freely (disabled in 4.4). 

