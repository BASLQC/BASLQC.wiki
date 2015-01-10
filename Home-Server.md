## Guides

* [NASpberry Pi](http://www.naspberrypi.com/transmission.html) - Designed for the Raspberry Pi and PogoPlug, but it can work on anything that runs Debian Linux.
* [Headless Deluge for Debian](https://docs.google.com/document/d/1cARrPUryp-X37QZy29hCMA3zVddDCg4NmBCIZEflel8/edit?pli=1)
* [Lifehacker - Turn an Old Computer into a Networked Backup Streaming or Torrenting Machine with Ubuntu](http://lifehacker.com/5919558/turn-an-old-computer-into-a-networked-backup-streaming-or-torrenting-machine-with-ubuntu)

## Port Forwarding Guide

(need to write about this critical router admin skill)

## SFTP

The SSH server provides a secure, easy-to-use alternative to FTP transfer. Just install SSH, and the server works out of the box, through the SSH port.

Then, on [a FTP Client such as Filezilla](https://it.unh.edu/sftp/filezilla.html), just set SFTP and connect, and you're done.

Of course, encrypted data will be transferred slightly slower than a basic FTP connection, so a good ol' FTP connection might be worth the trouble for unclassified files.

## FTP

After downloading with your torrent server, you can use FTP to obtain the actual files. This is the fastest way to download files, but not the safest or most straightforward way (SFTP is recommended instead).

[VSFTP Setup Guide](http://www.techrapid.co.uk/raspberry-pi/setup-ftp-server-raspberry-pi-vsftpd/)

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

Once your server is set up with SSH, edit the `/etc/ssh/sshd_config` and add this line at the end to enable SSH Tunneling:

    AllowTcpForwarding  yes

Run this command in a Linux terminal to start SSH Tunneling (add your own username and server address):

    ssh -D 9999 YourUsername@YourServerOrIP.org` 

Login to the SSH session, and a terminal session will begin. SSH Tunneling has also been enabled.

To use SSH Tunneling, point your browser's SOCKS proxy settings at `127.0.0.1:9999`. On Firefox, for example:

![](http://i.kinja-img.com/gawker-media/image/upload/s--_iCqi1I---/c_fit,fl_progressive,q_80,w_320/18s04c2psx9lkpng.png)

To tunnel other programs (torrent clients, Skype, etc.) you can also set their SOCKS proxy settings to `127.0.0.1:9999`.