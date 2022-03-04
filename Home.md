# Mirror tusachtiengviet.com
The website tusachtiengviet.com contains lots of books in pdf form for free download.  Say you want to bring some of these books with you to read, but you know Internet access is very expensive on a cruise, so you want to download them to your computer prior to your trip.  Here's how you can do that.

But first, let's get a quick look at the structure of the website:

* First, tusachtiengviet keeps the files well organized in categories which is very helpful because you may be interested in some subject more than others.  So first decide which category to download the files.
* Second, in each category, there are several books, listed in alphabetical order, and you can only see 10 at a time.  So you may have to browse through several pages to find the books you want to download.

Suppose you're short on time and just want to download a particular category, which may contain more than 30 books for example, then this script will help you download them quickly.

I'm interested in history books, so the example here is specifically about this category.

The history category contains 27 pages of books.  Here's the url to the last page in this category:  https://tusachtiengviet.com/p107/27/sach-su-dia

On this page (page 27) you'll see 2 books displayed for downloading:  

* `https://tusachtiengviet.com/p107a176/27/tu-yen-bai`
* `https://tusachtiengviet.com/p107a206/27/tran-hung-dao` 

Once you click on the url of the book you want to download, you're asked to 'click here' to download.  This 'click here' button contains the actual link to the pdf file.

This category contains 236 books so you'll need quite a lot of time and 'clicks' to download them all.  But with a bit of programming, you can download them all with a few lines of code.

To download the pdf files in the historical category which has 27 pages in total, you'll need to download the pages and parse for the link to each book.  Here is a script to download all the 27 pages and store them in a file called _tusach.tmp_.

`for i in {1..27}; do curl --silent https://tusachtiengviet.com/p107/$i/sach-su-dia >>tusach.tmp; done`

You want to pick out the locations of the pdf files.  So pick them out from the file above as follow:

`cat tusach.tmp |sed 's|itemprop="url"|\nitemprop="url" href|g'| sed 's|style|\nstyle|g' | grep itemprop |grep 'href href' | sed 's|href="|\nhttps://tusachtiengviet.com|g' | grep https |sed 's|"||g' >sachsudia.url.html`

The file _sachsudia.tmp_ should contain all 236 links to the pdf files.  You can find them here.

* https://tusachtiengviet.com/p107a1038/2/su-viet-doc-vai-quyen
* https://tusachtiengviet.com/p107a1039/2/than-nguoi-va-dat-viet
* https://tusachtiengviet.com/p107a1093/2/hitler-nguoi-phat-dong-the-chien-thu-hai

Now we have a list of url's which contain the url's for the pdf files.  These pages are the real ones we want to parse to get the pdf links.

Two ways you can download these pages:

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

Save the output above in a file named sachsudia.pdf.url.

Create a new function named downloadPDF to download these files as follow:

    #!/bin/bash -x
    
    # a list of web pages containing the pdf url's is stored in sachsudia.url.html
    downloadPDF() {
	while read LINE; do
		curl -O "$LINE"
		sleep 2
	done < <(cat "$@")
    }
    
    downloadPDF

And you can download each of them using curl command as follow:

`cat sachsudia.pdf.url | ./downloadPDF`

Now that you have all the code to download a set of pages, you can combine them all into 1 script as follow:

`for i in {1..27}; do curl --silent https://tusachtiengviet.com/p107/$i/sach-su-dia >>tusach.tmp; done |sed 's|itemprop="url"|\nitemprop="url" href|g'| sed 's|style|\nstyle|g' | grep itemprop |grep 'href href' | sed 's|href="|\nhttps://tusachtiengviet.com|g' | grep https |sed 's|"||g' | ./getPDF | ./downloadPDF`

Enjoy!
