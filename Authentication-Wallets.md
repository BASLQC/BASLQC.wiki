**Authentication Briefcase**

In the end, the brains of mankind can only remember so much, and we often throw up our hands and use one password for everything. So do it right

Benefits:

* You will only need to remember one master *passphrase*. What good is having a ton of good passwords when you can't even remember them?
* You can use many passphrases made up of random characters (or better yet, Diceware) in accounts for extra security, since you no longer need to remember them.
  * If the password hashes are ever leaked (which happens all the time), it will be more difficult to crack, and 
  * This also adds plausible deniability, since once the

Downsides:

* Make sure to make backups whenever new content is added. This is one 

## Categories

### Account Wallet

An account briefcase is just an encrypted file containing a database of accounts, passwords, and comments. 

> However, you will need to manually grab the passwords whenever you need them, so this is better for backups that don't need to be accessed daily.

* **KeePass** - A GUI account manager, using a 
  * On Linux, the open-source KeePassX program is used. Android uses KeePassDroid.

### System Wide Wallet

A system-wide wallet is fully integrated into the operating system, and is designed to handle

* [KDE Wallet](https://wiki.archlinux.org/index.php/KDE_Wallet) - A GPG-encrypted Authentication Wallet for the KDE Desktop Environment. It can securely store your WiFi passwords, your SSH certificates, even Firefox saved passwords (using an addon) for easy and safe backup.

### Storing GPG Keys

For extra security, you could probably use a Smart Card authentication system, where the key is stored on a smart card with it's own hardware decryption system.

* SIM Card Reader - A smart card uses exactly the same contacts as a SIM card, so just use a USB SIM Card reader. Make sure your hardware is safe, though.
* Yubikey - Just use USB or NFC (for smartphones). No smart card reader necessary.