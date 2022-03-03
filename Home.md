# Mirror tusachtiengviet.com
The website tusachtiengviet.com contains lots of books in pdf form for free download.  Say you want to bring some of these books with you to read, but you know Internet access is very expensive on a cruise, so you want to download them to your computer prior to your trip.  Here's how you can do that.
* First, tusachtiengviet keeps the files well organized in categories which is very helpful because you may be interested in some subject more than others.  So first decide which category to download the files.
* Second, in each category, there are several books, listed in alphabetical order, and you can only see 10 at a time.  So you may have to browse through several pages to find the books you want to download.

Suppose you're short on time and just want to download a particular category, which may contain more than 30 books for example, then this script will help you download them quickly.

I'm interested in history books, so the example here is specifically about this category.

The history category contains 27 pages of books.  Here's the url to the last page in this category:  https://tusachtiengviet.com/p107/27/sach-su-dia

On this page (page 27) you'll see 2 books displayed for downloading:  

* `https://tusachtiengviet.com/p107a176/27/tu-yen-bai`
* `https://tusachtiengviet.com/p107a206/27/tran-hung-dao` 

Once you click on the url of the book you want to download, you're asked to click here to download.  This 'click here' button contains the actual link to the pdf file.

This category contains 236 books.  If you're like me, you don't want to click several time to download 1 pdf file.  So I wrote this short program:

Download all 27 pages (html) into 1 file.  I named this file _sachsudia.all.html_
Then pick out the link to each page which contains the link to the pdf file.  You can do that by a short command: 

`for i in {1..27}; do curl --silent https://tusachtiengviet.com/p107/$i/sach-su-dia >>tusach.tmp; done`

You want to pick out the locations of the pdf files.  So pick them out from the file above as follow:
  `
`cat tusach.tmp |sed 's|itemprop="url"|\nitemprop="url" href|g'| sed 's|style|\nstyle|g' | grep itemprop |grep 'href href' | sed 's|href="|\nhttps://tusachtiengviet.com|g' | grep https>sachsudia.tmp`

The file sachsudia.tmp should contain all 263 links to the pdf files.  You can find them here.

* https://tusachtiengviet.com/p107a1038/2/su-viet-doc-vai-quyen"
* https://tusachtiengviet.com/p107a1039/2/than-nguoi-va-dat-viet"
* https://tusachtiengviet.com/p107a1093/2/hitler-nguoi-phat-dong-the-chien-thu-hai"

Remove the " at the end of each line and prepend each line with curl for downloading, as follow:

`sed 's|"||g' sachsudia.tmp | sed 's|^|curl --silent |g' >sachsudia.url.html`

Now we have a list of url's which contain the url's for the pdf files.

The file _sachsudia.url.html_ contains all pages to be downloaded and parsed for the url's of the pdf files.

Now you don't want to download all 236 files at once because the remote server might not be able to handle it.  So the best thing is to download a few files, wait for a bit, and continue.  To do that, we'll use this for loop:

    #!/bin/bash
    exec 4<sachsudia.url.html	             # opening  file via descriptor
    while read LINE <&4; do
        curl --silent $LINE >>html2pdf.tmp
        sleep 2                              # execute command
    done


A more sophisticated solution is to pipe out sachsudia.url.html to a function named getPDF().  The custom function getPDF() is as follow:

    #!/bin/bash -x

    # a list of web pages containing the pdf url's is stored in sachsudia.url.html
    # getPDF() will download these pages and store them in html2pdf.tmp
    # when all pages are downloaded and stored in html2pdf.tmp, we extract the pdf url's outside the while loop
    # then xtractItem() extracts <link> and <title> from these files
    getPDF() {
	while read LINE; do
		curl --silent "$LINE" >>html2pdf.tmp
		sleep 2
	done < <(cat "$@")
	cat html2pdf.tmp |sed 's|http|\nhttp|g' | sed 's|.pdf|.pdf\n|g' |grep pdf
    }

    getPDF

And you pipe the file to the getPDF() function as follow:

`cat sachsudia.url.html | ./getPDF`

btw, the wordle today is NASTY.  grep -o -w '\w\{5,5\}' words.txt | sort | uniq |grep 'n...y' |grep -v '[driveougmph]'|sort | uniq

Here is a list of url's for the pdf files after you've extracted them from the html file.

* https://tusachtiengviet.com/images/file/73RYtsUW1ggQAAoD/mot-con-gio-bui.pdf
* https://tusachtiengviet.com/images/file/Iqrzas3m2QgQAFcK/lich-su-ngan-nguoi-viet.pdf
* https://tusachtiengviet.com/images/file/FN2xL-_H2QgQAJd9/einstein-doi-song-va-tu-tuong.pdf




uppose you want to keep a copy of these books for your own library, you'll want to download them to your computer.Assume you have a file such as sachsudia.tail10.x which contains the following 3 lines:
curl --silent https://tusachtiengviet.com/p107a998/2/quan-luc-viet-nam-chong-tay-xam >>sachsudia.tail10.html
curl --silent https://tusachtiengviet.com/p107a537/mot-con-gio-bui >>sachsudia.tail10.html
curl --silent https://tusachtiengviet.com/p107a1186/lich-su-ngan-nguoi-viet >>sachsudia.tail10.html
And you want to execute these commands with a random pause to reduce the load on the server.  You can either insert a 'sleep' command after each line, like so:
curl --silent https://tusachtiengviet.com/p107a998/2/quan-luc-viet-nam-chong-tay-xam >>sachsudia.tail10.html
sleep 5
curl --silent https://tusachtiengviet.com/p107a537/mot-con-gio-bui >>sachsudia.tail10.html
sleep 5
curl --silent https://tusachtiengviet.com/p107a1186/lich-su-ngan-nguoi-viet >>sachsudia.tail10.html
Or you can write a small bash file to read each line in, and 'sleep' after each line, like so:
exec 4<sachsudia.tail10.x           # opening  file via descriptor
while read LINE <&4; do
    printf "%s\n" "$LINE"           # just to watch that command is proper
    $LINE                           # execute command
done

#so you parse the file and pick out the links to the pdf files
sed 's|.pdf|.pdf\n|g' sachsudia.tail10.html | grep pdf | sed 's|https|\nhttps|g' | grep https | grep pdf
