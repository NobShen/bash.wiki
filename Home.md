# Mirror tusachtiengviet.com
The website tusachtiengviet.com contains lots of books in pdf form for free download.  Say you want to bring some of these books with you to read, but you know Internet access is very expensive on a cruise, so you want to download them to your computer prior to your trip.  Here's how you can do that.
* First, tusachtiengviet keeps the files well organized in categories which is very helpful because you may be interested in some subject more than others.  So first decide which category to download the files.
* Second, in each category, there are several books, listed in alphabetical order, and you can only see 10 at a time.  So you may have to browse through several pages to find the books you want to download.

Suppose you're short on time and just want to download a particular category, which may contain more than 30 books for example, then this script will help you download them quickly.

I'm interested in history books, so the example here is specifically about this category.

The history category contains 27 pages of books.  Here's the url to the last page in this category:  https://tusachtiengviet.com/p107/27/sach-su-dia

On this page (27) you'll see 2 books displayed for downloading:  `https://tusachtiengviet.com/p107a176/27/tu-yen-bai` and `https://tusachtiengviet.com/p107a206/27/tran-hung-dao`.  Once you click on the url of the book you want to download, you're asked to click here to download.  This 'click here' button contains the actual link to the pdf file.

This category contains 236 books.  If you're like me, you don't want to click several time to download 1 pdf file.  So I wrote this short program:

Download all 27 pages (html) into 1 file.  I named this file _sachsudia.all.html_
Then pick out the link to each page which contains the link to the pdf file.  You can do that by a short command: 

`for i in {1..27}; do curl --silent https://tusachtiengviet.com/p107/$i/sach-su-dia >>tusach.tmp; done`

You want to pick out the locations of the pdf files.  So pick them out from the file above as follow:
  `
`cat tusach.tmp |sed 's|itemprop="url"|\nitemprop="url" href|g'| sed 's|style|\nstyle|g' | grep itemprop |grep 'href href' | sed 's|href="|\nhttps://tusachtiengviet.com|g' | grep https>sachsudia.tmp`

The file sachsudia.tmp should contain all 236 links to the pdf files.

* `* https://tusachtiengviet.com/p107a1038/2/su-viet-doc-vai-quyen" `
* `* https://tusachtiengviet.com/p107a1039/2/than-nguoi-va-dat-viet" `
* `* https://tusachtiengviet.com/p107a1093/2/hitler-nguoi-phat-dong-the-chien-thu-hai" `
* `* https://tusachtiengviet.com/p107a1094/2/dong-duong-1945-1973" `
* `* https://tusachtiengviet.com/p107a1114/2/quoc-su-di-bien" `
* `* https://tusachtiengviet.com/p107a1121/2/cong-du-tiep-ky" `
* `* https://tusachtiengviet.com/p107a1126/2/nam-hai-di-nhan" `
* `* https://tusachtiengviet.com/p107a1127/2/viet-dien-u-linh-tap" `
* `* https://tusachtiengviet.com/p107a1138/ba-ngay-cuoi-cung-tai-bo-tu-lenh-tuong-vu-van-giai" `
* `* https://tusachtiengviet.com/p107a1141/giam-muc-le-huu-tu-phat-diem-1945-1954" `
* `* https://tusachtiengviet.com/p107a1144/tuong-niem-40-nam-tet-mau-than-34-nam-tran-hai-chien-hoang-sa" `
* `* https://tusachtiengviet.com/p107a1145/dien-bien-phu-1954-ban-me-thuot-1975" `
* `* https://tusachtiengviet.com/p107a1148/qua-con-bao-du" `
* `* https://tusachtiengviet.com/p107a1149/nhung-chan-duong-gian-kho" `
* `* https://tusachtiengviet.com/p107a1166/einstein-doi-song-va-tu-tuong" `
* `* https://tusachtiengviet.com/p107a1186/lich-su-ngan-nguoi-viet" `
* `* https://tusachtiengviet.com/p107a176/27/tu-yen-bai" `
* `* https://tusachtiengviet.com/p107a206/27/tran-hung-dao" `
* `* https://tusachtiengviet.com/p107a210/26/hoang-hoa-tham" `
* `* https://tusachtiengviet.com/p107a222/26/vo-truong-toan" `
* `* https://tusachtiengviet.com/p107a223/26/phan-boi-chau-than-the-va-thi-van" `
* `* https://tusachtiengviet.com/p107a224/26/nam-bo-chien-su" `
* `* https://tusachtiengviet.com/p107a225/26/muoi-chin-sinh-vien-viet-nam-bi-truc-xuat" `
* `* https://tusachtiengviet.com/p107a226/26/hai-muoi-nam-cach-mang-hai-ngoai" `
* `* https://tusachtiengviet.com/p107a227/26/ha-noi" `
* `* https://tusachtiengviet.com/p107a228/26/khuon-mat-quang-ngai" `
* `* https://tusachtiengviet.com/p107a229/26/non-nuoc-xu-quang-tan-bien" `
* `* https://tusachtiengviet.com/p107a230/25/tim-hieu-dat-hau-giang" `
* `* https://tusachtiengviet.com/p107a231/25/su-lieu-phu-nam" `
* `* https://tusachtiengviet.com/p107a234/25/trong-giong-song-vi" `
* `* https://tusachtiengviet.com/p107a235/25/viet-hoa-thong-su" `
* `* https://tusachtiengviet.com/p107a236/25/viet-nam-thoi-khai-sinh" `
* `* https://tusachtiengviet.com/p107a237/25/su-dia-de-nhat" `
* `* https://tusachtiengviet.com/p107a238/25/su-dia-de-nhi" `
* `* https://tusachtiengviet.com/p107a239/25/lich-su-chu-quoc-ngu" `
* `* https://tusachtiengviet.com/p107a240/25/41-nam-lam-bao" `
* `* https://tusachtiengviet.com/p107a250/24/lich-su-nam-tien-cua-dan-toc-viet-nam" `
* `* https://tusachtiengviet.com/p107a251/24/cuoc-doi-cach-mang-cuong-de" `
* `* https://tusachtiengviet.com/p107a252/24/bien-hoa-su-luoc-toan-bien-quyen-2" `
* `* https://tusachtiengviet.com/p107a253/24/bien-hoa-su-luoc-toan-bien-quyen-1" `
* `* https://tusachtiengviet.com/p107a254/24/phan-tay-ho" `
* `* https://tusachtiengviet.com/p107a256/24/phan-thanh-gian" `
* `* https://tusachtiengviet.com/p107a258/24/ton-tho-tuong" `
* `* https://tusachtiengviet.com/p107a262/24/truong-vinh-ky" `
* `* https://tusachtiengviet.com/p107a266/24/luong-ngoc-quyen" `
* `* https://tusachtiengviet.com/p107a271/23/viet-nam-ngoai-giao-su" `
* `* https://tusachtiengviet.com/p107a272/23/phan-dinh-phung" `
* `* https://tusachtiengviet.com/p107a273/23/vinh-long-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a293/23/nha-cach-mang-ta-thu-thau" `
* `* https://tusachtiengviet.com/p107a302/23/nguyen-thai-hoc" `
* `* https://tusachtiengviet.com/p107a304/23/nguyen-trung-truc-anh-hung-dan-chai" `
* `* https://tusachtiengviet.com/p107a309/23/tinh-ben-tre-trong-lich-su-viet-nam" `
* `* https://tusachtiengviet.com/p107a310/23/tran-thu-do" `
* `* https://tusachtiengviet.com/p107a312/23/lam-son-thuc-luc" `
* `* https://tusachtiengviet.com/p107a316/22/vua-ham-nghi" `
* `* https://tusachtiengviet.com/p107a319/22/noi-ve-mien-nam" `
* `* https://tusachtiengviet.com/p107a320/22/dia-ly-viet-nam" `
* `* https://tusachtiengviet.com/p107a324/22/thu-that-dieu" `
* `* https://tusachtiengviet.com/p107a335/22/nguyen-truong-to" `
* `* https://tusachtiengviet.com/p107a336/22/de-tham-con-hum-yen-the" `
* `* https://tusachtiengviet.com/p107a340/22/tan-an-ngay-xua" `
* `* https://tusachtiengviet.com/p107a344/22/chan-dung-vo-tanh-va-nguoi-dan-go-cong" `
* `* https://tusachtiengviet.com/p107a349/22/go-cong-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a351/21/quang-trung" `
* `* https://tusachtiengviet.com/p107a352/21/ho-quy-ly" `
* `* https://tusachtiengviet.com/p107a353/21/viet-su-tieu-an" `
* `* https://tusachtiengviet.com/p107a354/21/dinh-tuong-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a356/21/viet-ly-to-nguyen" `
* `* https://tusachtiengviet.com/p107a368/21/nguyen-van-vinh" `
* `* https://tusachtiengviet.com/p107a370/21/pham-dinh-trong" `
* `* https://tusachtiengviet.com/p107a372/21/dia-du-cac-tinh-bac-ky" `
* `* https://tusachtiengviet.com/p107a374/21/quan-nhan-viet-qua-cac-thoi-dai" `
* `* https://tusachtiengviet.com/p107a375/20/nguyen-tri-phuong" `
* `* https://tusachtiengviet.com/p107a378/20/82-nam-viet-su-1802-1884-" `
* `* https://tusachtiengviet.com/p107a381/20/hoi-ky-1925-1964" `
* `* https://tusachtiengviet.com/p107a385/20/thoaithoai-ngoc-hau-va-nhung-cuoc-khai-pha-mien-hau-giang" `
* `* https://tusachtiengviet.com/p107a386/20/than-tich-duc-thanh-tran" `
* `* https://tusachtiengviet.com/p107a387/20/di-tim-an-duong-vuong-my-chau-trong-thuy" `
* `* https://tusachtiengviet.com/p107a411/20/chu-van-quoc-ngu-thoi-ky-dau-phap-thuoc" `
* `* https://tusachtiengviet.com/p107a418/20/tan-thuat-bai-say-khoi-nghia" `
* `* https://tusachtiengviet.com/p107a420/20/viet-nam-phat-giao" `
* `* https://tusachtiengviet.com/p107a424/19/phat-giao-viet-nam" `
* `* https://tusachtiengviet.com/p107a426/19/y-nghia-la-co-phat-giao" `
* `* https://tusachtiengviet.com/p107a430/19/lich-su-truyen-giao-o-viet-nam" `
* `* https://tusachtiengviet.com/p107a438/19/xu-tram-huong" `
* `* https://tusachtiengviet.com/p107a446/19/lich-su-dao-thien-chua-o-viet-nam-the-ky-16-18" `
* `* https://tusachtiengviet.com/p107a454/19/bac-lieu-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a455/19/quoc-su-tap-luc" `
* `* https://tusachtiengviet.com/p107a456/19/hoang-toc-luoc-bien" `
* `* https://tusachtiengviet.com/p107a458/19/nguon-goc-dan-toc-viet-nam" `
* `* https://tusachtiengviet.com/p107a468/18/chu-nghia-thuc-dan-phap-o-viet-nam" `
* `* https://tusachtiengviet.com/p107a474/18/viet-nam-thoi-banh-truong-tay-son" `
* `* https://tusachtiengviet.com/p107a475/18/ban-dao-a-rap" `
* `* https://tusachtiengviet.com/p107a476/18/the-luc-khach-tru-va-van-de-di-dan-vao-nam-ky" `
* `* https://tusachtiengviet.com/p107a477/18/vu-an-quoc-dan-dang" `
* `* https://tusachtiengviet.com/p107a478/18/con-lon-su-luoc" `
* `* https://tusachtiengviet.com/p107a479/18/con-lon-quan-dao-truoc-ngay-9-3-1945" `
* `* https://tusachtiengviet.com/p107a480/18/can-tho-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a485/18/nhung-trang-su-ve-vang-quyen-1" `
* `* https://tusachtiengviet.com/p107a492/17/nhung-trang-su-ve-vang-quyen-2" `
* `* https://tusachtiengviet.com/p107a496/17/vung-tau-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a498/17/nguyen-vong-quoc-gia-cua-dan-toc-viet-nam" `
* `* https://tusachtiengviet.com/p107a501/17/huynh-thuc-khang-con-nguoi-va-tho-van" `
* `* https://tusachtiengviet.com/p107a502/17/lich-su-chinh-tri-" `
* `* https://tusachtiengviet.com/p107a503/17/ca-mau-xua-va-an-xuyen-nay" `
* `* https://tusachtiengviet.com/p107a515/17/nguoi-hung-nuoc-viet" `
* `* https://tusachtiengviet.com/p107a517/17/phong-trao-duy-tan" `
* `* https://tusachtiengviet.com/p107a518/17/ky-niem-100-nam-phap-chiem-nam-ky" `
* `* https://tusachtiengviet.com/p107a519/16/nuoc-non-binh-dinh" `
* `* https://tusachtiengviet.com/p107a521/16/anh-thu-nuoc-viet" `
* `* https://tusachtiengviet.com/p107a522/16/nhung-cai-chet-trong-cach-mang-1-11-1963" `
* `* https://tusachtiengviet.com/p107a525/16/nguoi-my-lam-the-nao-de-giet-tong-thong-viet-nam" `
* `* https://tusachtiengviet.com/p107a526/16/viet-nam-mau-lua" `
* `* https://tusachtiengviet.com/p107a527/16/toi-giet-nguyen-binh" `
* `* https://tusachtiengviet.com/p107a528/16/cho-troi-bien-gioi-viet-nam-cao-mien" `
* `* https://tusachtiengviet.com/p107a529/16/nua-thang-trong-mien-that-son" `
* `* https://tusachtiengviet.com/p107a530/16/that-son-nhiem-mau" `
* `* https://tusachtiengviet.com/p107a533/15/sa-dec-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a534/15/long-que" `
* `* https://tusachtiengviet.com/p107a535/15/kien-hoa-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a537/mot-con-gio-bui" `
* `* https://tusachtiengviet.com/p107a538/15/nhung-ngay-cuoi-cung-cua-tong-thong-ngo-dinh-diem" `
* `* https://tusachtiengviet.com/p107a545/15/dat-viet-troi-nam" `
* `* https://tusachtiengviet.com/p107a546/15/ve-r" `
* `* https://tusachtiengviet.com/p107a547/15/co-do-hue" `
* `* https://tusachtiengviet.com/p107a548/15/chien-tranh-viet-nam" `
* `* https://tusachtiengviet.com/p107a550/15/bong-toi-di-qua-cuon-1-" `
* `* https://tusachtiengviet.com/p107a551/14/bong-toi-di-qua-cuon-2-" `
* `* https://tusachtiengviet.com/p107a552/14/ai-co-ve-qui-nhon" `
* `* https://tusachtiengviet.com/p107a553/14/lich-su-cac-quoc-gia-dong-nam-a-tru-viet-nam" `
* `* https://tusachtiengviet.com/p107a556/14/nam-muoi-bon-nam-hai-ngoai" `
* `* https://tusachtiengviet.com/p107a557/14/bong-toi-di-qua-cuon-3-" `
* `* https://tusachtiengviet.com/p107a558/14/cach-mang-va-hanh-dong" `
* `* https://tusachtiengviet.com/p107a562/14/trieu-hieu-cua-t-t-ngo-dinh-diem" `
* `* https://tusachtiengviet.com/p107a563/14/tong-thong-nguyen-van-thieu-va-van-de-chien-tranh-hay-hoa-binh" `
* `* https://tusachtiengviet.com/p107a564/14/con-duong-chinh-nghia-doc-lap-dan-chu" `
* `* https://tusachtiengviet.com/p107a565/13/bon-nam-hoat-dong-cua-chanh-phu" `
* `* https://tusachtiengviet.com/p107a566/13/doc-duong-so-mot" `
* `* https://tusachtiengviet.com/p107a568/13/lam-the-nao-de-giet-mot-tong-thong-cuon-1" `
* `* https://tusachtiengviet.com/p107a570/13/lam-the-nao-de-giet-mot-tong-thong-tap-2" `
* `* https://tusachtiengviet.com/p107a577/13/may-chang-trai-the-he-truoc" `
* `* https://tusachtiengviet.com/p107a579/13/saigon-september-45" `
* `* https://tusachtiengviet.com/p107a581/13/hai-muoi-nam-qua" `
* `* https://tusachtiengviet.com/p107a582/13/viet-nam-nhan-vat-chi-vung-bien" `
* `* https://tusachtiengviet.com/p107a586/13/nhung-ngay-chua-quen" `
* `* https://tusachtiengviet.com/p107a587/12/1965-viec-tung-ngay" `
* `* https://tusachtiengviet.com/p107a588/12/1966-viec-tung-ngay" `
* `* https://tusachtiengviet.com/p107a589/12/1967-viec-tung-ngay" `
* `* https://tusachtiengviet.com/p107a590/12/1968-viec-tung-ngay" `
* `* https://tusachtiengviet.com/p107a591/12/1969-viec-tung-ngay" `
* `* https://tusachtiengviet.com/p107a597/12/viet-su-thong-lam" `
* `* https://tusachtiengviet.com/p107a598/12/su-quan-trong-cua-dong-duong-truoc-mat-quoc-te" `
* `* https://tusachtiengviet.com/p107a599/12/phong-trao-dai-dong-du" `
* `* https://tusachtiengviet.com/p107a601/12/luoc-khao-binh-che-viet-nam-qua-cac-thoi-dai" `
* `* https://tusachtiengviet.com/p107a611/11/dai-nam-nhat-thong-chi-tap-thuong" `
* `* https://tusachtiengviet.com/p107a618/11/viet-su-tan-bien-cuon-1" `
* `* https://tusachtiengviet.com/p107a620/11/viet-su-tan-bien-quyen-3" `
* `* https://tusachtiengviet.com/p107a622/11/viet-su-tan-bien-quyen-7" `
* `* https://tusachtiengviet.com/p107a625/11/viet-su-tan-bien-quyen-2" `
* `* https://tusachtiengviet.com/p107a635/11/dai-nam-nhat-thong-chi-tap-ha" `
* `* https://tusachtiengviet.com/p107a636/11/viet-su-tan-bien-quyen-5" `
* `* https://tusachtiengviet.com/p107a637/11/hoang-viet-gia" `
* `* https://tusachtiengviet.com/p107a639/11/viet-su-tan-bien-quyen-4" `
* `* https://tusachtiengviet.com/p107a643/10/viet-su-tan-bien-quyen-6" `
* `* https://tusachtiengviet.com/p107a646/10/luoc-khao-ve-khoa-cu-viet-nam" `
* `* https://tusachtiengviet.com/p107a652/10/le-hoan" `
* `* https://tusachtiengviet.com/p107a653/10/bang-quan-cong" `
* `* https://tusachtiengviet.com/p107a655/10/tinh-do-vuong" `
* `* https://tusachtiengviet.com/p107a656/10/vua-le-chieu-thong" `
* `* https://tusachtiengviet.com/p107a664/10/dai-nam-nhat-thong-chi-tinh-thanh-hoa-tap-thuong" `
* `* https://tusachtiengviet.com/p107a665/10/dai-nam-nhat-thong-chi-tinh-thanh-hoa-tap-ha" `
* `* https://tusachtiengviet.com/p107a681/10/truong-vinh-ky" `
* `* https://tusachtiengviet.com/p107a682/9/doi-tai-hoa" `
* `* https://tusachtiengviet.com/p107a687/9/thuyet-mac" `
* `* https://tusachtiengviet.com/p107a688/9/cu-tran-cao-van" `
* `* https://tusachtiengviet.com/p107a699/9/dan-toc-cham-luoc-su" `
* `* https://tusachtiengviet.com/p107a700/9/viet-su-xu-dang-trong" `
* `* https://tusachtiengviet.com/p107a701/9/viet-nam-phap-thuoc-su" `
* `* https://tusachtiengviet.com/p107a708/9/dai-nam-nhat-thong-chi-kinh-su" `
* `* https://tusachtiengviet.com/p107a713/9/gia-dinh-xua-va-nay" `
* `* https://tusachtiengviet.com/p107a714/9/lich-su-noi-chien-o-viet-nam-tu-1771-den-1802" `
* `* https://tusachtiengviet.com/p107a715/8/hung-khi-tay-son" `
* `* https://tusachtiengviet.com/p107a716/8/viet-nam-gam-voc" `
* `* https://tusachtiengviet.com/p107a717/8/van-lang-di-su" `
* `* https://tusachtiengviet.com/p107a725/8/su-lieu-viet-nam" `
* `* https://tusachtiengviet.com/p107a727/8/viet-nam-quoc-dan-dang" `
* `* https://tusachtiengviet.com/p107a741/8/tap-san-su-dia-19-20" `
* `* https://tusachtiengviet.com/p107a750/8/ben-giong-lich-su" `
* `* https://tusachtiengviet.com/p107a751/8/nguon-goc-dan-toc-viet-nam" `
* `* https://tusachtiengviet.com/p107a752/8/phan-boi-chau-nien-bieu" `
* `* https://tusachtiengviet.com/p107a753/7/ky-niem-100-nam-nam-sinh-phan-boi-chau" `
* `* https://tusachtiengviet.com/p107a759/7/nha-cach-mang-nguyen-an-ninh" `
* `* https://tusachtiengviet.com/p107a763/7/chan-lap-phong-tho-ky" `
* `* https://tusachtiengviet.com/p107a764/7/vuong-an-thach" `
* `* https://tusachtiengviet.com/p107a765/7/tuan-chang-trai-nuoc-viet" `
* `* https://tusachtiengviet.com/p107a766/7/tuan-chang-trai-nuoc-viet-quyen-2" `
* `* https://tusachtiengviet.com/p107a767/7/tran-quy-cap" `
* `* https://tusachtiengviet.com/p107a768/7/chi-si-nguyen-quang-dieu" `
* `* https://tusachtiengviet.com/p107a769/7/dong-duong-ngay-xua-va-ngay-nay" `
* `* https://tusachtiengviet.com/p107a772/6/viet-nam-thoi-phap-do-ho" `
* `* https://tusachtiengviet.com/p107a773/6/hoi-kin-nguyen-an-ninh" `
* `* https://tusachtiengviet.com/p107a775/6/cong-than-luc" `
* `* https://tusachtiengviet.com/p107a783/6/viet-nam-giao-su" `
* `* https://tusachtiengviet.com/p107a784/6/viet-nam-giao-su-quyen-2" `
* `* https://tusachtiengviet.com/p107a800/6/neo-ve-cua-y" `
* `* https://tusachtiengviet.com/p107a801/6/cuoc-doi-tranh-dau-cua-gandhi" `
* `* https://tusachtiengviet.com/p107a805/6/ai-nam-quan" `
* `* https://tusachtiengviet.com/p107a811/6/nhung-nguoi-tu-cuoi-cung" `
* `* https://tusachtiengviet.com/p107a814/5/viet-nam-mot-troi-tam-su" `
* `* https://tusachtiengviet.com/p107a819/5/tran-ha-lao-1971" `
* `* https://tusachtiengviet.com/p107a820/5/cuoc-triet-thoai-cao-nguyen-1975" `
* `* https://tusachtiengviet.com/p107a831/5/nam-phuong-phat-tich" `
* `* https://tusachtiengviet.com/p107a832/5/duc-co-quan" `
* `* https://tusachtiengviet.com/p107a851/5/hong-duc-ban-do" `
* `* https://tusachtiengviet.com/p107a861/5/nhung-nam-mat-trang-1" `
* `* https://tusachtiengviet.com/p107a862/5/nhung-nam-ma" `
* `* https://tusachtiengviet.com/p107a864/5/phat-giao-viet-nam" `
* `* https://tusachtiengviet.com/p107a865/4/luoc-su-phat-giao-an-do" `
* `* https://tusachtiengviet.com/p107a881/4/dia-ly-bien-dong-voi-hoang-sa-va-truong-sa" `
* `* https://tusachtiengviet.com/p107a886/4/angkor-de-thien-de-thich-" `
* `* https://tusachtiengviet.com/p107a890/4/nhung-tran-danh-chien-xa-dam-mau-nhat-lich-su" `
* `* https://tusachtiengviet.com/p107a895/4/nhat-ban-su" `
* `* https://tusachtiengviet.com/p107a896/4/nhat-ban-su-luoc-quyen-2" `
* `* https://tusachtiengviet.com/p107a899/4/trung-quoc-su-luoc" `
* `* https://tusachtiengviet.com/p107a900/4/ly-thuong-kiet-quyen-1" `
* `* https://tusachtiengviet.com/p107a901/4/ly-thuong-kiet" `
* `* https://tusachtiengviet.com/p107a902/3/nam-bac-tranh-hung" `
* `* https://tusachtiengviet.com/p107a905/3/nam-hoa-kinh" `
* `* https://tusachtiengviet.com/p107a906/3/quan-luc-viet-nam-chong-bac-xam-va-nam-tien-quyen-2" `
* `* https://tusachtiengviet.com/p107a921/3/lich-su-ngu-hanh-son" `
* `* https://tusachtiengviet.com/p107a955/3/nhat-ky-do-tho" `
* `* https://tusachtiengviet.com/p107a958/3/con-rong-viet-nam" `
* `* https://tusachtiengviet.com/p107a959/3/viet-su-yeu-linh" `
* `* https://tusachtiengviet.com/p107a960/3/loi-khai-cua-nguoi-tinh-nghi" `
* `* https://tusachtiengviet.com/p107a964/3/nguoi-viet-tai-dong-au" `
* `* https://tusachtiengviet.com/p107a998/2/quan-luc-viet-nam-chong-tay-xam"`

Remove the " at the end of each line and prepend each line with curl for downloading, as follow:

sed 's|"||g' sachsudia.tmp | sed 's|^|curl --silent |g' >sachsudia.url.html

Now we have a list of url's which contain the url's for the pdf files.

The file sachsudia.url.html contains all pages to be downloaded and parsed for the url's of the pdf files.

Now you don't want to download all 236 files at once because the remote server might not be able to handle it.  So the best thing is to download a few files, wait for a bit, and continue.  To do that, we'll use this for loop:

    #!/bin/bash
    exec 4<sachsudia.url.html	        # opening  file via descriptor
    while read LINE <&4; do
        printf "%s\n" "$LINE" 		# just to watch that command is proper
        $LINE
        sleep $[ ( $RANDOM % 10 )  + 1 ]s       		# execute command
    done


while read i; do echo $i; sleep 2; done < sachsudia.url.html




After you've downloaded all the 27 pages, you can extract the locations of the pdf files with this command:

 `sed 's|.pdf|.pdf\n|g' sachsudia.all.html | grep pdf | sed 's|https|\nhttps|g' | grep https | grep pdf`

btw, the wordle today is NASTY.  grep -o -w '\w\{5,5\}' words.txt | sort | uniq |grep 'n...y' |grep -v '[driveougmph]'|sort | uniq

cat 2.tmp|sed 's|https|\nhttps|g' | sed 's|.pdf|.pdf\n|g' |grep pdf >>9.tmp

curl --silent https://tusachtiengviet.com/p107a1127/2/viet-dien-u-linh-tap |sed 's|https|\nhttps|g' | sed 's|.pdf|.pdf\n|g' |grep pdf >>9.tmp

Here is a list of url's for the pdf files after you've extracted them from the html file.

* https://tusachtiengviet.com/images/file/73RYtsUW1ggQAAoD/mot-con-gio-bui.pdf
* https://tusachtiengviet.com/images/file/Iqrzas3m2QgQAFcK/lich-su-ngan-nguoi-viet.pdf
* https://tusachtiengviet.com/images/file/FN2xL-_H2QgQAJd9/einstein-doi-song-va-tu-tuong.pdf
* https://tusachtiengviet.com/images/file/3qg5b2lq2AgQANQx/nhung-chang-duong-gian-kho.pdf
* https://tusachtiengviet.com/images/file/9WNBip-h2QgQAOZZ/qua-con-bao-du.pdf
* https://tusachtiengviet.com/images/file/cWH3SFab2QgQABUi/dien-bien-phu-1954-ban-me-thuot-1975.pdf
* https://tusachtiengviet.com/images/file/9GPZ6lab2QgQABR3/tuong-niem-40-nam-tet-mau-than.pdf
* https://tusachtiengviet.com/images/file/tpEFgRWV2QgQAJgD/giam-muc-le-huu-tu-phat-diem.pdf
* https://tusachtiengviet.com/images/file/bph9HZ-O2QgQAD0M/3-ngay-cuoi-cung.pdf
* https://tusachtiengviet.com/images/file/jfYRY0122QgQAAgA/viet-dien-u-linh-tap-.pdf
* https://tusachtiengviet.com/images/file/ssNWbUx22QgQAEUv/nam-hai-di-nhan.pdf
* https://tusachtiengviet.com/images/file/VBzXMjxg2QgQALo2/cong-du-tiep-ky.pdf
* https://tusachtiengviet.com/images/file/sQ-Zg_pO2QgQANY4/quoc-su-di-bien.pdf
* https://tusachtiengviet.com/images/file/rELoILIN2QgQALtH/dong-duong-1945-1973.pdf
* https://tusachtiengviet.com/images/file/9dlZzbIN2QgQAGpF/hitler-nguoi-phat-dong-the-chien-thu-hai.pdf
* https://tusachtiengviet.com/images/file/q8FpiaKg2AgQAFMk/than-nguoi-va-dat-viet.pdf
* https://tusachtiengviet.com/images/file/bxk94_wo1ggQAMI0/su-viet-doc-vai-quyen.pdf
* https://tusachtiengviet.com/images/file/wOnWAihJ2AgQAGwP/quan-luc-viet-nam-chong-tay-xam.pdf
* https://tusachtiengviet.com/images/file/CRzScUQI2AgQACxl/nguoiviettaidongau1.pdf
* https://www.tusachtiengviet.com/images/file/AEuyblUC2AgQAJgZ/loi-khai-doan-van-toai-220p.pdf
* https://www.tusachtiengviet.com/images/file/6Cc8n1QC2AgQANVW/viet-su-yeu-linh.pdf
* https://www.tusachtiengviet.com/images/file/xfcBSlMC2AgQAMV_/con-rong-viet-nam-bao-dai-2.pdf
* https://tusachtiengviet.com/images/file/t9Ak1DQT2AgQALhL/nhat-ky-do-tho.pdf
* https://tusachtiengviet.com/images/file/OntBJ9GQ1wgQAGBD/lich-su-ngu-hanh-son.pdf
* https://tusachtiengviet.com/images/file/G1CJi8Fr1wgQAK5a/quan-luc-vn-chong-bac-xam-va-nam-tien.pdf
* https://tusachtiengviet.com/images/file/U3JvHD9q1wgQANUo/nam-hoa-kinh.pdf
* https://tusachtiengviet.com/images/file/TOJUiDNG1wgQAJRg/nam-bac-tranh-hung.pdf
* https://tusachtiengviet.com/images/file/73RYtsUW1ggQAAoD/mot-con-gio-bui.pdf
* https://tusachtiengviet.com/images/file/Iqrzas3m2QgQAFcK/lich-su-ngan-nguoi-viet.pdf
* https://tusachtiengviet.com/images/file/FN2xL-_H2QgQAJd9/einstein-doi-song-va-tu-tuong.pdf
* https://tusachtiengviet.com/images/file/3qg5b2lq2AgQANQx/nhung-chang-duong-gian-kho.pdf
* https://tusachtiengviet.com/images/file/9WNBip-h2QgQAOZZ/qua-con-bao-du.pdf
* https://tusachtiengviet.com/images/file/cWH3SFab2QgQABUi/dien-bien-phu-1954-ban-me-thuot-1975.pdf
* https://tusachtiengviet.com/images/file/9GPZ6lab2QgQABR3/tuong-niem-40-nam-tet-mau-than.pdf
* https://tusachtiengviet.com/images/file/tpEFgRWV2QgQAJgD/giam-muc-le-huu-tu-phat-diem.pdf
* https://tusachtiengviet.com/images/file/bph9HZ-O2QgQAD0M/3-ngay-cuoi-cung.pdf
* https://tusachtiengviet.com/images/file/jfYRY0122QgQAAgA/viet-dien-u-linh-tap-.pdf
* https://tusachtiengviet.com/images/file/ssNWbUx22QgQAEUv/nam-hai-di-nhan.pdf
* https://tusachtiengviet.com/images/file/VBzXMjxg2QgQALo2/cong-du-tiep-ky.pdf
* https://tusachtiengviet.com/images/file/sQ-Zg_pO2QgQANY4/quoc-su-di-bien.pdf
* https://tusachtiengviet.com/images/file/rELoILIN2QgQALtH/dong-duong-1945-1973.pdf
* https://tusachtiengviet.com/images/file/9dlZzbIN2QgQAGpF/hitler-nguoi-phat-dong-the-chien-thu-hai.pdf
* https://tusachtiengviet.com/images/file/q8FpiaKg2AgQAFMk/than-nguoi-va-dat-viet.pdf
* https://tusachtiengviet.com/images/file/bxk94_wo1ggQAMI0/su-viet-doc-vai-quyen.pdf
* https://tusachtiengviet.com/images/file/wOnWAihJ2AgQAGwP/quan-luc-viet-nam-chong-tay-xam.pdf
* https://tusachtiengviet.com/images/file/CRzScUQI2AgQACxl/nguoiviettaidongau1.pdf
* https://www.tusachtiengviet.com/images/file/AEuyblUC2AgQAJgZ/loi-khai-doan-van-toai-220p.pdf
* https://www.tusachtiengviet.com/images/file/6Cc8n1QC2AgQANVW/viet-su-yeu-linh.pdf
* https://www.tusachtiengviet.com/images/file/xfcBSlMC2AgQAMV_/con-rong-viet-nam-bao-dai-2.pdf
* https://tusachtiengviet.com/images/file/t9Ak1DQT2AgQALhL/nhat-ky-do-tho.pdf
* https://tusachtiengviet.com/images/file/OntBJ9GQ1wgQAGBD/lich-su-ngu-hanh-son.pdf
* https://tusachtiengviet.com/images/file/G1CJi8Fr1wgQAK5a/quan-luc-vn-chong-bac-xam-va-nam-tien.pdf
* https://tusachtiengviet.com/images/file/U3JvHD9q1wgQANUo/nam-hoa-kinh.pdf
* https://tusachtiengviet.com/images/file/TOJUiDNG1wgQAJRg/nam-bac-tranh-hung.pdf
* https://tusachtiengviet.com/images/file/tNNHnCBB1wgQALJg/ly-thuong-kiet-quyen-2.pdf
* https://tusachtiengviet.com/images/file/0dh_e7E81wgQAKEv/ly-thuong-kiet-quyen-1.pdf
* https://tusachtiengviet.com/images/file/UHpaIzs21wgQADo7/trung-quoc-su-luoc.pdf
* https://tusachtiengviet.com/images/file/3Pdmt9wl1wgQAC4p/nhat-ban-su-luoc-quyen-2.pdf
* https://tusachtiengviet.com/images/file/5HUH684i1wgQAAR9/nhat-ban-su-luoc-quyen-1.pdf
* https://tusachtiengviet.com/images/file/Y9EVDg751ggQAGc-/nhung-tran-danh-chien-xa.pdf
* https://tusachtiengviet.com/images/file/kol_0sHc1ggQAJUT/angkor.pdf
* https://tusachtiengviet.com/images/file/HJxrv76l1ggQAFpx/dia-ly-bien-dong-voi-hoang-sa-va-truong-sa.pdf
* https://tusachtiengviet.com/images/file/NVus_mNr1ggQAN1K/lu-o-c-su-pha-t-giao-a-n-do-.pdf
* https://tusachtiengviet.com/images/file/2goFm2Jr1ggQAGQj/phat-giao-viet-nam.pdf
* https://tusachtiengviet.com/images/file/03DoU8Fm1ggQABRG/nhung-nam-mat-trang-2.pdf
* https://tusachtiengviet.com/images/file/6EpowsBm1ggQABZe/nhung-nam-mat-trang-1.pdf
* https://tusachtiengviet.com/images/file/gfAqRxlY1ggQAP9T/hong-duc-ban-do.pdf
* https://tusachtiengviet.com/images/file/ktM5hphD1ggQADF-/duc-co-quan-.pdf
* https://tusachtiengviet.com/images/file/HsgCiNBB1ggQAJsz/nam-phuong-phat-tich.pdf
* https://tusachtiengviet.com/images/file/y5hEqCgv1ggQAFEd/cuoctrietthoaicaonguyen-small-.pdf
* https://tusachtiengviet.com/images/file/ccONCzAv1ggQAHAY/tran-ha-lao-1971-small-.pdf
* https://tusachtiengviet.com/images/file/VlIqpzEq1ggQAFEX/viet-nam-mot-troi-tam-su-small-.pdf
* https://tusachtiengviet.com/images/file/w2pHUf4o1ggQAOwy/nhung-nguoi-tu-cuoi-cung-small-.pdf
* https://tusachtiengviet.com/images/file/J8l7CJsi1ggQAFdj/ai-nam-quan.pdf
* https://tusachtiengviet.com/images/file/DJAcPO8Y1ggQAFl3/cuoc-doi-tranh-dau-cua-gandhi.pdf
* https://tusachtiengviet.com/images/file/ahwY_2oY1ggQAIQ5/neo-ve-cua-y.pdf
* https://tusachtiengviet.com/images/file/gzotzS0C1ggQAH0t/viet-nam-giao-su-quyen-2.pdf
* https://tusachtiengviet.com/images/file/W8BwTkH-1QgQAF5A/viet-nam-giao-su-q-1-phan-phat-huon-.pdf
* https://tusachtiengviet.com/images/file/pjEkLYPn1QgQACkn/cong-than-luc.pdf
* https://tusachtiengviet.com/images/file/JEX_NTLi1QgQABJT/hoi-kin-nguyen-an-ninh.pdf
* https://tusachtiengviet.com/images/file/SZ-vty_i1QgQAJBV/viet-nam-thoi-phap-do-ho.pdf
* https://tusachtiengviet.com/images/file/3qv_TUPa1QgQAEcv/dong-duong-ngay-xua-va-ngay-nay.pdf
* https://tusachtiengviet.com/images/file/zAKtiJrY1QgQAAcx/chi-si-nguyen-quang-dieu.pdf
* https://tusachtiengviet.com/images/file/Qd1rgPDX1QgQAENU/tran-quy-cap.pdf
* https://tusachtiengviet.com/images/file/pk75cmzW1QgQAMV3/tuan-chang-trai-nuoc-viet-quyen-2.pdf
* https://tusachtiengviet.com/images/file/ctcv53bV1QgQAFZb/tuan-chang-trai-nuoc-viet-quyen-1.pdf
* https://tusachtiengviet.com/images/file/BuCu3EnP1QgQACZ5/vuong-an-thach.pdf
* https://tusachtiengviet.com/images/file/gcc_Q7XJ1QgQAHFa/chan-lap-phong-tho-ky.pdf
* https://tusachtiengviet.com/images/file/4dT_M5TF1QgQAF8E/nha-cach-mang-nguyen-an-ninh.pdf
* https://tusachtiengviet.com/images/file/ASt4fsCw1QgQALJp/ky-niem-100-nam-nam-sinh-phan-boi-chau.pdf
* https://tusachtiengviet.com/images/file/QAOREAix1QgQALhW/phan-boi-chau-nien-bieu.pdf
* https://tusachtiengviet.com/images/file/3jOkPVuu1QgQACUz/nguon-goc-dan-toc-viet-nam.pdf
* https://www.tusachtiengviet.com/images/file/ZL5cnFmu1QgQANZE/ben-giong-lich-su.pdf
* https://tusachtiengviet.com/images/file/_Njeh_ai1QgQAKMR/tap-san-su-dia-19-20.pdf
* https://tusachtiengviet.com/images/file/ZEGz08bn1QgQAEA6/viet-nam-quoc-dan-dang.pdf
* https://tusachtiengviet.com/images/file/G9QSqwJ71QgQABNx/su-lieu-viet-nam.pdf
* https://tusachtiengviet.com/images/file/exjHnnFf1QgQAFAL/van-lang-di-su.pdf
* https://tusachtiengviet.com/images/file/TQMFym9f1QgQAOI9/viet-nam-gam-voc.pdf
* https://tusachtiengviet.com/images/file/8Iu43m5f1QgQAFxh/hung-khi-tay-son.pdf
* https://tusachtiengviet.com/images/file/ibIFlW1f1QgQADlb/lich-su-noi-chien-o-viet-nam.pdf
* https://tusachtiengviet.com/images/file/kQ1ENmxf1QgQAMMQ/gia-dinh-xua-va-nay.pdf
* https://tusachtiengviet.com/images/file/SPD2uohR1QgQAAI6/dai-nam-nhat-thong-chi-kinh-su.pdf
* https://tusachtiengviet.com/images/file/6etOWMo61QgQAJ5i/viet-nam-phap-thuoc-su.pdf
* https://tusachtiengviet.com/images/file/7HQC2sg61QgQAIYh/viet-su-xu-dang-trong.pdf
* https://tusachtiengviet.com/images/file/Pj4ry8c61QgQAAwL/dan-toc-cham-luoc-su.pdf
* https://tusachtiengviet.com/images/file/AOKbWcYv1QgQAJw0/cu-tran-cao-van.pdf
* https://tusachtiengviet.com/images/file/F763NxIv1QgQALEx/thuyet-mac.pdf
* https://tusachtiengviet.com/images/file/NMbSjvYn1QgQAGFr/doi-tai-hoa.pdf
* https://tusachtiengviet.com/images/file/cND1se4m1QgQAA4F/truong-vinh-ky.pdf
* https://tusachtiengviet.com/images/file/L7reNe8K1QgQAEco/dai-nam-nhat-thong-chi-tinh-thanh-hoa-tap-ha.pdf
* https://tusachtiengviet.com/images/file/T9R3x-0K1QgQAKhy/dai-nam-nhat-thong-chi-tinh-thanh-hoa-tap-thuong.pdf
* https://tusachtiengviet.com/images/file/lfukJmUF1QgQAJhs/vua-le-chieu-thong.pdf
* https://tusachtiengviet.com/images/file/ISJccs0D1QgQAMBV/tinh-do-vuong.pdf
* https://tusachtiengviet.com/images/file/OfoZ5nUB1QgQAORu/bang-quan-cong.pdf
* https://tusachtiengviet.com/images/file/WKcleZL_1AgQAHkR/le-hoan.pdf
* https://tusachtiengviet.com/images/file/AAGzJDvy1AgQAG1j/luoc-khao-ve-khoa-cu-viet-nam.pdf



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
