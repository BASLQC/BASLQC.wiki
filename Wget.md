Wget is far from a command-line file downloader. It can download entire websites and all content. Never lose a site again.

The proper usage is to download an entire website with wget, and then download it again (or at the same time) with WARC option enabled. 

This way, you will have a copy that you can view locally, as well as a WARC copy that can be imported into the Internet Archive Wayback Machine.

## Wget: Download an entire website

This example will download everything on `http://aya.shii.org` (change it to the website you want), and save it to a folder. 

All links will be converted into internal links, for viewing on a computer or rehosting.

    wget -mbc -np "http://aya.shii.org" \
        --continue \
        --convert-links \
        --adjust-extension \
        --page-requisites --no-check-certificate --restrict-file-names=nocontrol \
        -e robots=off \
        --waitretry 5 \
        --timeout 60 \
        --tries 5 \
        --wait 2 \
        ––limit-rate=500k \
        ––backup-converted \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"

The progress bars and list of downloaded links will be logged in `wget-log`, or `wget-log.1` or 2, or etc. Use the following command to show the very end of the wget-log file (since it can get long):

    cat wget-log | tail

If wget ever gets interrupted for any reason, just run the command again, since it has the `--continue` option on it and can start from where you left off.

### Option Explanation

* `--wait` - (Important) Set how many seconds to wait before grabbing the next file. Good etiquette is 20 seconds between each file, otherwise you might get added to a blacklist!
* `--limit-rate=20K` - (Important) Set a limit on how much bandwidth to consume from the site, just in case the server might block you if you consume too much.
* `-k` or `-K` or `--backup-converted` - keep original file as `*.orig` after `--adjust-extension`. Otherwise, when remirroring with wget, each page will be redownloaded.

## Wget WARC

> **Note:** The WARC Option was added in Wget 1.14. If you are using Debian Wheezy, you must upgrade to Debian Jessie to be able to use it.

This example will download from `http://aya.shii.org` and create a nice WARC file named `aya.shii.org`, that the Internet Archive can import.

    wget -mbc -np "http://aya.shii.org" \
        --continue \
        --page-requisites --no-check-certificate --restrict-file-names=nocontrol   -e robots=off \
        --waitretry 5 \
        --timeout 60 \
            --tries 5 \
        --wait 2 \
        ––limit-rate=500k \
        --warc-file=aya.shii.org \
        --warc-cdx \
        --warc-max-size=1G \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"

## Sources

http://bogdan.org.ua/2011/01/09/my-favourite-command-line-for-mirroring-with-wget.html