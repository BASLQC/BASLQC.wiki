Wget is far from a command-line file downloader. It can download entire websites and all content. Never lose a site again.

## Download an entire website

This example will download everything on http://aya.shii.org, and save it to a folder.

All links will be converted into internal links, for viewing on a computer or rehosting.

    wget -mbc -np "http://aya.shii.org" \
        --convert-links \
        --adjust-extension \
        --page-requisites --no-check-certificate --restrict-file-names=nocontrol \
        -e robots=off \
        --waitretry 5 \
        --timeout 60 \
        --tries 5 \
        --wait 1 \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"

* `-k` or `-K` - keep original file as `*.orig` after `--adjust-extension`. Otherwise, when remirroring with wget, each page will be redownloaded.

## Wget WARC

This example will create a nice WARC file, that the Internet Archive can import.

    wget -mbc -np "http://aya.shii.org" \
        --page-requisites --no-check-certificate --restrict-file-names=nocontrol   -e robots=off \
        --waitretry 5 \
        --timeout 60 \
            --tries 5 \
        --wait 1 \
        --warc-file=aya.shii.org \
        --warc-cdx \
        --warc-max-size=1G \
        --user-agent "Mozilla/5.0 (Windows; U; Windows NT 6.1; en-US) AppleWebKit/533.20.25 (KHTML, like Gecko) Version/5.0.4 Safari/533.20.27"