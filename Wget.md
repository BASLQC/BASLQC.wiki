Wget is far from a mere command-line file downloader. It can download entire websites and all content. Never lose a site again. It comes with Mac OS X and Linux. Windows users [can download it here.](https://eternallybored.org/misc/wget/)

1. Download an entire website [[with wget, links converted.|wget#wget-download-an-entire-website-for-local-view]]
2. Download the entire website, [[this time with WARC option enabled.|wget#wget-warc]]
3. Compress the folder with [7zip.](http://www.7-zip.org/)
4. Upload the `7z`, the `WARC.gz`, and the `WARC.xml.gz` to the [Internet Archive.](http://archive.org) They'll take files of any size.

That way, you will have a copy that you can view locally, as well as a WARC copy that can be imported into the Internet Archive Wayback Machine.

## Wget: Download an entire website for local view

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
        --limit-rate=500k \
        --backup-converted \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"

The progress bars and list of downloaded links will be logged in `wget-log`, or `wget-log.1` or 2, or etc. **Use the following command to check Wget's progress** (press Ctrl-C to stop):

    tail -f wget-log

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
        --limit-rate=500k \
        --warc-file=aya.shii.org \
        --warc-cdx \
        --warc-max-size=1G \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"

The progress bars and list of downloaded links will be logged in `wget-log`, or `wget-log.1` or 2, or etc. **Use the following command to check Wget's progress** (press Ctrl-C to stop):

    tail -f wget-log

If wget ever gets interrupted for any reason, just run the command again, since it has the `--continue` option on it and can start from where you left off.

## Sources

http://bogdan.org.ua/2011/01/09/my-favourite-command-line-for-mirroring-with-wget.html