> **Note:** This guide is only for TI-Nspire (black and white screen) models with Ndless 3.1 installed.

Nlaunch is a Boot2 exploit that bypasses all known protections made by TI, such as the following:

* either a development or production OS (the RSA signature is ignored)
* accordingly, any modified official OS
* either a CAS or non-CAS OS (bits indicating the type of model are ignored)
* an OS whose version number is earlier than the minimum version normally installable, written before the beginning of the NAND filesystem (the anti-downgrade protection is ignored) 

It replaces the OSLauncher of old, which was patched over by TI's update protections in OS 2.0.

## Preparations

Make sure that you have [[Ndless 3.1 installed|Nspire Ndless]] before proceeding.

To send files to the TI-Nspire, use the **TI-Nspire Computer Link** program.

### Download NLaunch

1. [Download and extract the nLauncher archive](http://tiplanet.org/forum/archives_voir.php?id=12547).
2. From the `TI-Nspire` folder, send the entire `ndless` folder to your calculator. (Overwrite existing files/folders as necessary.)

## nTNOC

nTNOC is a tool that deletes the calculator's onboard Boot2 update package (as well as an unused `samples.zip` archive) to keep it from interfering with the downgrade.

1. Download and extract [nTNOC from TI-Planet.](http://tiplanet.org/forum/archives_voir.php?id=6566)
2. Send the `ntnoc.tns` file to the `ndless` folder in your calculator. Overwrite existing files/folders if necessary.
3. In the `ndless` folder launch `ntnoc`. If the calculator reboots, try again.
4. Type **Esc** once complete.
5. Remove the `ntnoc` file in the `ndless` folder.

## Install Boot2 v1.4

Boot2 v1.4 needs to be intsalled, since it contains the exploit that Nlaunch uses.

1. Download and extract [nsNandMgr from TI-Calc.](http://www.ticalc.org/archives/files/fileinfo/457/45717.html)
2. Send the `nsNandMgr.tns` file to the `ndless` folder in your calculator. Overwrite existing files/folders if necessary.
3. In the `ndless` folder launch `nsNandMgr`.
4. Type `2` then `2` to flash Boot2 1.4.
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

## Install nLaunch

> **Warning:** Installing nLaunch will format all data in your calculator. Make sure all data on the calculator has been backed up.

1. Unplug the USB cord and remove a battery for 5 seconds.
2. Put the battery back in but don't turn on the calculator.
3. Press and hold the 3 following keys:
  * Touchpad: `Doc` + `Enter` + `EE`
  * Clickpad: `Home` + `Enter` + `P`
4. Without releasing those keys, press `On` to turn on the calculator.
5. Around 60% of the loading bar, you should enter the maintenance menu.
  * If not, remove a battery and go back to step 2.
6. Type `4` then `1` to delete the OS and all data.
7. Once it's done, press any key to restart. You will get an **Operating system not found** message.
8. Plug in the calculator to the PC (with a USB cable), and open up TI-Nspire Computer Link.
9. Create an `ndless` folder in the root of the calculator, and send the `ndless_resources.tns` file into it.
  * `ndless_resources.tns` can be found under `NL_3.1-3.2_switchpack/TI-Nspire/ndless/` 
10. Send the entire `nlaunch` folder to the root of the calculator.
  * If your calculator is a non-CAS model, send the folder `NL_3.1-3.2_switchpack/TI-Nspire/non-CAS/nlaunch` .
  * If your calculator is a CAS model, send the folder `NL_3.1-3.2_switchpack/TI-Nspire/CAS/nlaunch` .
11. Send either 'nlaunch.tno' (TI-Nspire non-CAS) or 'nlaunch.tnc' (TI-Nspire CAS) to the calculator. Ignore any error messages.
12. Once the calculator displays **Loading Operating System** and finishes booting, nLaunch has been successfully installed.
  * If it's still stuck at the **Operating system not found** message, try again from step 11.
  * If it's still stuck after multiple tries, you'll have to send [the official OS 3.1](http://tiplanet.org/forum/archives_list.php?id=OS+Nspire) instead of `nlaunch.tno/tnc` and start over.

## Using nLaunch Dual-boot

In this example, we are currently using OS v3.1 + Ndless.

To switch to OS v3.2:

1. Enter the `nlaunch` folder in the Nspire.
2. Rename the `phoenix.back` file to `phoenix` .
3. Press the `Reset` button on the back of the calculator.

The calculator will restart into OS v3.2.

To return to OS v3.1 + Ndless, just repeat the same steps.

## Creating your own images

(needs elaboration)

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

* [Omnimaga - nLaunch](http://www.omnimaga.org/index.php?topic=15464.0)
* [TI-Planet: Critor - Installation Ndless 3.2 Switch](http://tiplanet.org/forum/viewtopic.php?t=11025&p=134150&lang=en)
* [Hackspire - Operating System](http://hackspire.unsads.com/wiki/index.php/Operating_System) - States that the correct key combination to enter maintenence mode on the Touchpad is Doc+Enter+EE .
