The Kindle 3/Keyboard was the apex of Kindle devices, when they still held an aura of mystique. It has a beautiful e-Ink Pearl display, beaten only in speed by newer screens. It has a full physical keyboard, which, while not the most comfortable, handily beats touchscreen madness. 

Most of all, it was the last Kindle to have (and still has) free international 3G internet access. I can't tell you how many times this has saved my hide while traveling in Asia, or just looking up stuff where no internet exists.

However, the Kindle 3 has it's limitations. For one, the web browser is terrible. It's slow and insufferable, (though luckily it managed to get a patch for ) It "doesn't support multiple windows", which would be fine if there was a button that allowed you to open the link in the current window. But you can't/

## Opening links without Multiple Windows

[As kindle3zeng states](http://www.mobileread.com/forums/showpost.php?p=1563496&postcount=46), there are two methods of working around the issue of multiple window links:

1. Patch libwebkit to fix the root cause of the issue.
2. Patch Readability to convert all "New Tab" links to ordinary links when Article Mode is enabled.

We've archived download links [to these files at the Internet Archive.](https://ia601507.us.archive.org/18/items/readabilitymod_KUAL)

### Readability Mod

This mod modifies Article Mode to function significantly better.

Most of all, it also converts all "New Tab/New Window" links into normal links that your Kindle can open. This is a killer feature

* [kindle3zeng's Readability Mod for KUAL](http://www.mobileread.com/forums/showpost.php?p=2593037&postcount=62) Based on Neftaly's Readability Mod, it retains all features and adds some improvements. This adds the ability to install using KUAL (no more mucking around with USB Networking). We recommend it.
  * To install, you must have Jailbreak and KUAL on your Kindle.
  * Extract the entire contents of [the Readability Mod](http://www.mobileread.com/forums/attachment.php?attachmentid=109337&d=1376386010) to your Kindle. `article_mode` should be in the extensions folder.
  * Then, enter KUAL, click "Article Mode", and click "Enable New Tab open".
* (Lost) [Neftaly's Readability Mod 0.1](http://www.mobileread.com/forums/archive/index.php/t-101705.html) - Neftaly originally conceived the idea of extending the Readability Mod to fix issues with new tab links. However, all links to his version are dead. Use kindle3zeng's version instead.

### libWebkit Mod

Another method is to hack libWebkit itself to fix the issue. This is more invasive, and doesn't work all the time (maybe if someone messed with and cross-compiled the libWebkit source code from Amazon's site, it could work better).

* [Basic libWebkit Patch](http://www.mobileread.com/forums/showthread.php?t=135011) - [Download](https://gsnippet.googlecode.com/files/webpatch-0.3.7z) - A Chinese forum user on Baidu has produced a hack for libWebkit. [Yifan Lu reviewed the mods](http://www.mobileread.com/forums/showpost.php?p=1560144&postcount=7), and states that he replaced all instances of "_blank" and "target" with random stuff like "xxxxx" and "tbrget". This will allow most new windows to open, but anything that opens new windows in another method or using javascript won't be affected.
  * The better way of doing it would be to look for the source file that handles opening new window in the Webkit WebCore source and make it return without a new window and recompile it. This will take a long time to set up though because you also need to cross-compile stuff like fb and libcurl. This will have to do for now. 

### README IN ENGLISH - WELL ALMOST

This patch package Hack, Kindle 3 browser to provide the following functionality:

A new window to open in the original window (hacked by ctc).
2. Increase download both pdf. Epub file format.

The software already includes the the ctc webpatch patch, see http://hi.baidu.com/44670

[Download](https://gsnippet.googlecode.com/files/webpatch-0.3.7z)

**Important**

Original files in the patch package does not modify the system, if installed, the browser does not work, uninstall method:
Remove files in Kindle / webkit directory coverage webpatch file, then you can restart.
After successfully uninstalled, Kindle / webkit directory more a file uninstall.log.

If you use this patch does not work, but I hope to use this patch as soon as possible,
Your / mnt / us / webkit / backup directory / mnt / usr / webkit / install.log file can be packaged to compression to us, we give it a try can not solve.

### Search Engine Mod

## Duokan

The stock Kindle OS is incredibly limited. For one, the PDF reader is terrible, and there is no support for EPUB. The music player (for audiobooks or reading tracks) is also incredibly limited in functionality.