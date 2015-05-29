The Sony PRS-T3 is the latest eReader sold by Sony, which offers a Pearl e-Ink screen with far higher resolution and DPI (1024x768) than previous models, and a firmware based on Android 2.3; which, if ever rooted, would make it the first Android 2.3 compatible eReader; a significant upgrade over Android 2.1 on the Nook, and Android 2.2 on the PRS-T1/T2, since Android 2.3 has a far larger application database.

Currently, the PRS-T3 does not have a software-based root yet, but work is underway by Rupor and Yokowa to bring the power of the PRS-T3 to the rest of us.

## Built-in Functions
 
In the meantime, however, you'll just have to use it as a typical eReader.

The Sony PRS-T3's functions are no different than the PRS-T1/T2; they just work better. Check the PRS-T1/T2 guide for information on converting books.

## Tips and Tricks (No Root Needed)

### Custom Fonts

### Kindle Comic Converter

The PRS-T3, with it's extra large (1024x768) resolution and high DPI, is the perfect device for reading comic books or manga. While it would definitely be more convenient to download manga straight from MangaFox if the device was rooted, for now we will have to stick with manual conversion.

Ironically, the Kindle Comic Converter's primary function is to create EPUBs; the EPUBs are optionally converted to MOBI for use on Kindles. Download it from [this site.](http://kcc.vulturis.eu/) The forums also have some [useful information.](http://www.mobileread.com/forums/showthread.php?t=207461)

First, obtain the images for your comic/manga. If it is manga, the best way to download a full set of images is to download the chapter from the translator (usually credited at the end of each chapter). Then put the images into a folder, numbered in the page number order desired (0001.jpg, 0002.jpg, 0015.jpg). If you obtained it from the original translators, it should be numbered correctly. Use leading zeros to ensure that the reader orders them correctly.

Then, open up Kindle Comic Converter. Click **Advanced** to enable extra settings, and make the settings as follows:

* Profile: Other
* Target format: EPUB
* Horizontal mode: Recommended; otherwise, landscape pages will be cut in half. Though that will depend on what you prefer.
* Width: 758
* Height: 934
* PNG Output: (Only enable this if your source images are PNG and not JPEG, otherwise it is a waste of space)
* All other: Disabled

> **Note:** Unfortunately, due to the lack of downscaling, the image cannot be larger than the screen. This means that JPEG zoom-in quality will be low, even though normal quality is high. Theoretically, though; this will not affect PNG files, which are lossless. 

---

* [Source: KCC Github Wiki - Sony PRS-T3 Settings](https://github.com/ciromattia/kcc/wiki/NonKindle-devices#sony-prs-t3)

## Rooting

Currently, there is no software-based root exploit available for the PRS-T3, since Sony has patched most of the security holes used to install new firmware in the PRS-T2 and T2. All firmware update files must be digitally signed by Sony to be installed. 

Finally, although it would be a piece of cake to run one of the many Gingerbread rooting apps on the PRS-T3, the ADB interface has been disabled by Sony, and Android apps cannot be installed from the browser.

And most of all, Sony has discontinued the Sony Reader in America, removing a major base of interested developers from the effort.

### Hardware Rooting

[Coby123](http://cobe123.wordpress.com/), a Taiwanese modder, sells rooted Sony PRS-T3S readers for hundreds of dollars. Unfortunately, since he milking his method for profit, and the mod involves difficult external hardware flashing anyway, he does not share his method or his tools with anyone.

However, Mobileread Forum member Yokowa has [rooted his PRS-T3 using an external hardware flasher,](http://www.mobileread.com/forums/showpost.php?p=2859443&postcount=26) in a similar manner as Coby123. After obtaining root, he was able to create a system dump, which is a critical first step to discover a software-based exploit.

### Rupor's Proposed SPI-to-SDCard Root

Rupor, the Russian modder who made the jailbreak for the PRS-T1 and T2, has taken up the project to root the PRS-T3 thanks to the dumps provided by Yokowa. 

The only real means of rooting the PRS-T3 is to flash a rooted firmware. This is no easy task, given that the PRS-T3 expects all updates to be cryptographically signed with a private key. Discovering that private key would require the coming of the second Geohot; but there may be shortcuts around the security.

His proposal is to use an SPI to microSD card interface to [trick the PRS-T3 into installing unsigned, rooted firmware.](http://www.mobileread.com/forums/showpost.php?p=2860926&postcount=34) It involves emulating an SDCard with an SPI interface, allowing the PRS-T3 to verify the signature of the official `update.img`, and when the PRS-T3 tries to install the image, the SPI flasher transmits the rooted `update.img` instead.

Alternatively, for a pure software based root, the `Sony EBX-5059` Update package in `/usr/local/sony/bin/functions-c`'s `unpack_package_updater()` could be modified to [replace the official `update.img` with the rooted `update.img`.](http://www.mobileread.com/forums/showpost.php?p=2861683&postcount=37)

This method takes a lot of time and coordination between Yokowa and Rupor to develop, but is definitely worth the effort to create one of the only Android 2.3 eReaders in existence.