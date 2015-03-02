## Guides

* [NASpberry Pi](http://www.naspberrypi.com) - Designed for the Raspberry Pi and PogoPlug, but it can work on anything that runs Debian Linux.
* [Headless Deluge for Debian](https://docs.google.com/document/d/1cARrPUryp-X37QZy29hCMA3zVddDCg4NmBCIZEflel8/edit?pli=1)
* [Lifehacker - Turn an Old Computer into a Networked Backup Streaming or Torrenting Machine with Ubuntu](http://lifehacker.com/5919558/turn-an-old-computer-into-a-networked-backup-streaming-or-torrenting-machine-with-ubuntu)

## External Hard Drive Storage

If you're using a Raspberry Pi or other ARM board for your server, you will want an external hard drive for larger data storage. Here's how you mount it to a specific directory at every boot.

## Torrent Server

### Torrent Client

Since all Linux torrent clients use `libtorrent` at their core, base performance will be similar. However, each client brings with it special features that can increase CPU or memory usage, so choose the client that fits the strength of your seedbox.

[From this performance chart](http://www.raspberrypi.org/forums/viewtopic.php?f=7&t=881), most torrent clients will consume less than 80MBs of RAM.

* **Transmission** - Best lightweight torrent client, ideal for the Raspberry Pi. A bit lightweight on features, but good enough for the basics and easy to install.
  * [Install](http://www.naspberrypi.com/transmission.html)
  * [Change Username/Password](http://superuser.com/a/113652)
* **rtorrent** + rutorrent - `rtorrent` is a command-line based torrent client with a huge load of features. `rutorrent` is a Web interface for `rtorrent`, which presents all options in a charming GUI. However, it can be very difficult to install and configure, and consumes slightly more processing power than Transmission.
* **Deluge** - A good balance of features and weight over Tranmission. If you can definitely spare 50MBs of RAM, this is what you want. Easy to install.
* **QBittorrent** - A uTorrent-style client for Linux.

### Blacklists

Usually, the only way DMCAs can be issued against torrent peers is by connecting to the network and recording every single IP address.

One way to combat this is to install a public blacklist, which refuses to connect to peers associated with DMCA-issuing activity. 

* [iBlocklist](https://www.iblocklist.com/) - Best free blocklist directory. 
* Tranmission Blacklist - https://giuliomac.wordpress.com/2014/02/19/best-blocklist-for-transmission/

### Torrent Encryption

If your ISP is deliberately slowing down, scanning, or blocking torrents, you can obfuscate torrent data by enabling encryption. It takes up more CPU power, and needs a bit more time, but that's nothing compared to throttling.

Transmission generally prefers peers with encryption enabled, but you can require peers to have it. 

> **Note:** This does not anonymize or hide your IP Address! If that is necessary, [you will need a good VPN](http://www.naspberrypi.com/openvpn.html) that allows torrents.

## Port Forwarding Guide

(need to write about this critical router admin skill)

## SFTP

The SSH server provides a secure, easy-to-use alternative to FTP transfer. Just install SSH, and the server works out of the box, through the SSH port.

Then, on [a FTP Client such as Filezilla](https://it.unh.edu/sftp/filezilla.html), just set SFTP and connect, and you're done.

Of course, since encrypted data is sent a bit slower, good ol' FTP connection might be worth the trouble for unclassified files.

* [Raspberry Pi Documentation - SFTP](http://www.raspberrypi.org/documentation/remote-access/ssh/sftp.md)

## Read-Only FTP

You can use FTP, the fastest way to download files. However, it can be a bit difficult to set up, so it's only necessary if download speed is a high priority (such as with video streaming).

> **Note:** Make sure your FTP server is read-only. It is not recommended to use FTP to write files (use SFTP instead).

You have the option of either making the FTP anonymous (anybody in the world can download), or login required (using a special FTP user with a password).

[VSFTP Setup Guide](http://www.techrapid.co.uk/raspberry-pi/setup-ftp-server-raspberry-pi-vsftpd/)

### Streaming Video from FTP Server

First, open the FTP server in a browser using `ftp://` . Next, copy the URL of the video to play. Finally, follow these instructions to stream them in your favorite media player.

* VLC or Media Player Classic 
  * First, open the FTP server in a browser. You can do this using `ftp://` .
  * Next, copy the URL of the video to play. 
  * Finally, click **Open Network Stream** (or Open File?), and paste the video URL.
* [Android + MX Player](http://www.techlife.net/2014/05/how-to-stream-movies-from-your-pc-to-your-phone-or-tablet.html)

### Anonymous FTP Server

In an Anonymous FTP Server, anyone in the world can access and download from the FTP server (but cannot upload).

http://www.g-loaded.eu/2008/12/02/set-up-an-anonymous-ftp-server-with-vsftpd-in-less-than-a-minute/

### Create FTP User

Alternatively, if you don't want public access, you can create a read-only FTP account (with no SSH privileges). Create such a user with this command:

    sudo useradd -m -G ftp -s /sbin/nologin -d /home/ftpuser ftpuser

VSFTP's most famous security feature is the user chroot, which ensures that FTP users can only access their own home directory. This is absolutely critical if your server is exposed to the outside internet, functioning as a second line of defense in case your user password is compromised.

Add these lines to the end of `/etc/vsftpd.conf` .

    chroot_local_user=YES
    allow_writeable_chroot=YES

### Dynamic DNS Address

If you are using a Dynamic DNS address instead of an IP, make sure to specify it in `/etc/vsftpd.conf` :
 
    # Dynamic DNS Address
    pasv_addr_resolve=YES
    pasv_address=yourserver.com

### Enable FTP Passive Mode

FTP Passive Mode uses multiple ports (for [various reasons](http://slacksite.com/other/ftp.html)) instead of just TCP Port 21, and it is strongly recommended to enable it.

However, you will need to port forward a large port range to make this possible.

First, edit `/etc/vsftpd.conf`, and add these settings to set a specific port range for FTP Passive Mode.

    port_enable=YES
    pasv_min_port=65400
    pasv_max_port=65534

Next, if you are using a router (if it can transmit WiFi, it is a router), make sure to port forward TCP Port 21 and the port range selected (in this case, TCP `65400-65534`). After you restart VSFTP, FTP Passive Mode will work.

## Dynamic DNS with DuckDNS

Since IP Addresses are difficult to remember, and often change weekly, it is strongly recommended to use a Dynamic DNS to access your server instead of a bare IP Address.

We chose DuckDNS because it was well documented, easy to use, and free. But any other Dynamic DNS service could work. You can even host a basic website this way (though too much traffic might be in violation of your home broadband policy).

[Follow the installation guide here.](https://www.duckdns.org/install.jsp)

### SSH Tunneling

SSH Tunneling makes it possible to use your home network as a secure proxy server. 

This way, you can use it to bypass network restrictions (such as anti-torrent policies), or access the internet in a safe, encrypted manner (to keep your browsing packets secret at Starbucks unsecured WiFi).

On the SSH Server, edit the `/etc/ssh/sshd_config` and add this line at the end to enable SSH Tunneling:

    AllowTcpForwarding  yes

Run this command in a Linux terminal to start SSH Tunneling (add your own username and server address):

    ssh -D 9999 YourUsername@YourServerOrIP.domain 

Login to the SSH session, and a terminal session will begin. SSH Tunneling has also been enabled.

To use SSH Tunneling, point your browser's SOCKS proxy settings at `127.0.0.1:9999`. On Firefox, for example:

![](http://i.kinja-img.com/gawker-media/image/upload/s--_iCqi1I---/c_fit,fl_progressive,q_80,w_320/18s04c2psx9lkpng.png)

To tunnel other programs (torrent clients, Skype, etc.) you can also set their SOCKS proxy settings to `127.0.0.1:9999`.

## OpenVPN Server

SSH Tunneling can be a hassle to work with, especially on Windows and Android. A VPN has better cross-platform support, so try OpenVPN.

* [OpenVPN Install Script](https://github.com/Nyr/openvpn-instline

Run the OpenVPN install script on your home server's command line as root.

     ./openvpn-install.sh

Press Enter to everything until it asks you for a client name. Choose a name for your first OpenVPN username.

This command will run for quite a long time. 

When it is done generating  RSA public key primes, it may ask you for an IP address if your server is NATed. This typically means you have a modern/router. Just enter your router/modems IP address. You can figure out this address by searching "what is my IP address" on Google.

Now you need to copy the .ovpn file to the device you plan to use the OpenVPN client on. Make sure your device has the OpenVPN client installed. Then import the .ovpn file and then you're ready to rumble!