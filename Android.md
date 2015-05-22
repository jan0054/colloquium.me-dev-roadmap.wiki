Android app updates and info are posted here. <br><br>

To-do: 找一個好用的side-nav (nav drawer) library <br><br>

Timeline(塗鴉牆)流程與資料結構:<br>
新增一個android studio project (不要用中央數學的去改),app id跟package name改成 com.cmenvi.app Parse的專案也換成cm_envi (已分享權限), 這個是一個環工系的會議要用.<br>

資料結構主要有兩層, Post(貼文)跟Comment(回應), Post有存comments陣列(該Post回文) , Comment也有欄位是post (該回文的母帖文),所以是雙向的資料庫關聯. <br>
Post要用的欄位：content (內文) image (附圖) author/author name (作者) 其他的目前這版沒有要用到 <br>
Comment要用的欄位: content (內文) author/author name (作者) 其他的目前沒要用到 <br>

權限控管為限Person才能新增且回文, 但User可瀏覽 <br>

畫面共三個, 一個清單顯示所有貼文, 點進去貼文全文+下面清單列出回文+最底下可新增回文, 第三個是新增貼文的畫面, 可打字以及選擇新增照片/選擇現有照片. 概念圖請見下面圖片 <br>

![](http://colloquium.me/wp-content/uploads/2015/05/Screen-Shot-2015-05-22-at-4.58.04-PM.png)