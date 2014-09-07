> **Note:** This guide is only for TI-Nspire CX models with Ndless 3.1 installed (OS versions 3.1-3.2.3).

Nlaunch is a Boot2 exploit that allows users to run any kind of OS on the Nspire without regard for version, model, or source checking. This also makes it possible to dual-boot OS versions.

It replaces the OSLauncher of old, which was patched over by TI's update protections in OS 2.0.

## Preparations

> **Note:** This guide uses Critor's premade 3.1/3.2 nLaunch OS files, so you don't need to create them. (should make a guide on how to do so... though I guess that will be for OS 3.6)

1. Make sure that you have [[Ndless 3.1 installed|Nspire Ndless]] before proceeding.
2. To send files and firmware installers to the TI-Nspire, use the **TI-Nspire Computer Link** program or some equivalent. Just drag and drop into the calculator.

### Download NLaunch

1. [Download and extract the nLauncher archive](http://tiplanet.org/forum/archives_voir.php?id=12547).
2. From the `TI-Nspire CX` folder, send the entire `ndless` folder to your calculator. (Overwrite existing files/folders as necessary.)

## nTNOC

nTNOC is a tool that deletes the calculator's onboard Boot2 update package (as well as an unused `samples.zip` archive) to keep it from interfering with the downgrade.

1. Download and extract [nTNOC from TI-Planet.](http://tiplanet.org/forum/archives_voir.php?id=6566)
2. Send the `ntnoc.tns` file to the `ndless` folder in your calculator. Overwrite existing files/folders if necessary.
3. In the `ndless` folder launch `ntnoc`. If the calculator reboots, try again.
4. Type **Esc** once complete.
5. Remove the `ntnoc` file in the `ndless` folder.

## Install Boot2 v3.1.0.16

> **Note:** Skip this guide if you are currently running OS 3.1.0.392, 3.2.0.1212, 3.2.0.1219 or 3.2.3.1233. These versions already have Boot2 3.1.0.16 installed.

Boot2 v3.1.0.16 needs to be installed, since it contains the exploit that Nlaunch uses.

1. Download and extract [nsNandMgr from TI-Calc.](http://www.ticalc.org/archives/files/fileinfo/457/45717.html)
2. Send the `nsNandMgr.tns` file to the `ndless` folder in your calculator. Overwrite existing files/folders if necessary.
3. In the `ndless` folder launch `nsNandMgr`.
4. Type `2` then `2` to flash Boot2 3.1.
5. Press `0` to return to the main menu once complete.
6. Check the **Boot order** line on the screen:
  * If it shows **Boot2 Diags**, leave it alone.
  * If it shows **Diags Boot2**, press `4` and then `6` to switch and `0`.
7. Press **0** to quit.
8. To save space, remove the `boot2.img` and `nsnandmgr` files in the 'ndless' folder.

## Free Up Space with nCleaner

The TI-Nspire has some hidden system files that you probably don't need. Use nCleaner to delete them and free up space.

1. Download and extract [nCleaner from TI-Calc.](http://tiplanet.org/forum/archives_voir.php?id=6656)
2. Send the `nCleaner.tns` file to the `ndless` folder in your calculator. Overwrite existing files/folders if necessary.
3. In the `ndless` folder, launch `ncleaner`.
4. Check all unneeded items by clicking down the Touchpad (or clicking the center button on the Clickpad), and validate with `Enter`.
5. Press `Esc` once complete.
4. To save space, remove the `ncleaner` file in the `ndless` folder.

## Install nLaunch

> **Warning:** Installing nLaunch will format all data in your calculator. Make sure that all data on the calculator has been backed up to your computer.

1. Unplug your calculator from the computer.
2. Unscrew the battery cover on the back of the calculator, and unplug the battery. Then plug it back in, and put the cover back on.
3. Press and hold the 3 following keys: `Doc` + `Enter` + `EE`
4. Without releasing those keys, press `On` .
5. Around 60% of the loading bar, you should enter the maintenance menu.
  * If not, remove a battery and go back to step 2.
6. Type `4` then `1` to delete the OS and all data.
7. Once it's done, press any key to restart. You will get an **Operating system not found** message.
8. Plug the calculator into the PC (with a USB cable), and open TI-Nspire Computer Link.
9. Create an `ndless` folder in the root of the calculator, and send the `ndless_resources.tns` file into it.
  * `ndless_resources.tns` can be found under `NL_3.1-3.2_switchpack/TI-Nspire/ndless/` 
10. Send the entire `nlaunch` folder to the root of the calculator.
  * If your calculator is a non-CAS model, send the folder `NL_3.1-3.2_switchpack/TI-Nspire CX/non-CAS/nlaunch/` .
  * If your calculator is a CAS model, send the folder `NL_3.1-3.2_switchpack/TI-Nspire CX/CAS/nlaunch/` .
11. Send either `nlaunch.tco` (TI-Nspire CX non-CAS) or `nlaunch.tcc` (TI-Nspire CX CAS) to the calculator. Ignore any error messages.
12. Once the calculator displays **Loading Operating System** and finishes booting, nLaunch has been successfully installed.
  * If it's still stuck at the **Operating system not found** message, try again from step 11.
  * If it's still stuck after multiple tries, you'll have to send [the official OS 3.1](http://tiplanet.org/forum/archives_list.php?id=OS+Nspire) instead of `nlaunch.tco/tcc` and start over.

## Using nLaunch Dual-boot

Once nLaunch is installed, it runs OS v3.2.3 out of the box.

To switch to OS v3.1 + Ndless:

1. Enter the `nlaunch` folder in the Nspire.
2. Rename the `phoenix.back` file to `phoenix` .
3. Press the `Reset` button on the back of the calculator.

The calculator will restart into OS v3.1 + Ndless.

To return to OS v3.2.3, just repeat the same steps.

## CAS Firmware on Non-CAS Calculators

> **Warning:** We do not sanction nor recommend the abuse of nLaunch to bypass test restrictions on CAS calculators. We warn you that some testing organizations will check for and reprimand violators, [such as in Portugal.](http://tiplanet.org/forum/viewtopic.php?t=12227)  
> If you are an educator concerned about students using CAS on your tests, simply plug their calculator into the Nspire crib, and update them all to 3.2.4 or higher. This will disable Ndless and NLaunch entirely.

Since CAS calculators are physically the same as non-CAS calculators, nLaunch can be used to bypass model checking and install CAS firmware on the cheaper, non-CAS calculators. 

It was an unintended and undocumented side effect of the power of nLaunch, and took quite a bit of innovation and risk-taking to produce, putting it far beyond the layman's ability. Nevertheless, in response, TI was forced to release OS 3.2.4, which disables both Ndless and nLaunch.

---

1. Backup the original `phoenix.old.tns` file (under the `nlaunch` folder in the TI-Nspire) to your computer.
2. Delete `phoenix.old.tns` from the TI-Nspire.
3. Send the `NL_3.1-3.2_switchpack/TI-Nspire CX/CAS/nlaunch/phoenix.old.tns` file to the `nlaunch` folder on your calculator.
4. Rename `phoenix.old.tns` to `phoenix.tns` (on the calculator).
5. Press the `Reset` button on the back of the calculator.

Your TI-Nspire will boot into a CAS variant of OS 3.1. 

> **Notice:** Your TI-Nspire will still identify as a non-CAS calculator to *TI-Nspire Computer Link*, so you still need to use `.tco` files. In the future, don't forget to dual-boot back into the non-CAS firmware before you make any firmware updates.

To switch back to a non-CAS firmware, follow these steps:

1. Enter the `nlaunch` folder in the Nspire.
2. Rename the `phoenix.old` file to `phoenix` .
3. Press the `Reset` button on the back of the calculator.

And just repeat these steps to switch back to CAS anytime.

## Sources

* [Github: Excale - nLaunchy](https://github.com/Excale/nLaunchy)
* [Omnimaga - Installing CAS on TI-Nspire CX non-CAS](http://www.omnimaga.org/general-calculator-help/installing-cas-on-ti-nspire-cx-non-cas/60/)
* [TI-Planet (fr) - 
Ndless et l'OS 3.2 enfin ensemble dans ta TI-Nspire CX!](http://tiplanet.org/forum/viewtopic.php?t=11569)