Android app updates and info are posted here. <br><br>
```
//main palette for kknn 

+ (UIColor*) accent_color
{
    return [UIColor colorWithRed:83.0/255.0 green:109.0/255.0 blue:254.0/255.0 alpha:1];
}
+ (UIColor*) primary_text
{
    return [UIColor colorWithRed:33.0/255.0 green:33.0/255.0 blue:33.0/255.0 alpha:1];
}
+ (UIColor*) secondary_text
{
    return [UIColor colorWithRed:114.0/255.0 green:114.0/255.0 blue:114.0/255.0 alpha:1];
}
+ (UIColor*) divider_color
{
    return [UIColor colorWithRed:182.0/255.0 green:182.0/255.0 blue:182.0/255.0 alpha:1];
}
+ (UIColor*) primary_color
{
    return [UIColor colorWithRed:158.0/255.0 green:158.0/255.0 blue:158.0/255.0 alpha:1];
}
+ (UIColor*) dark_primary
{
    return [UIColor colorWithRed:97.0/255.0 green:97.0/255.0 blue:97.0/255.0 alpha:1];
}
+ (UIColor*) light_primary
{
    return [UIColor colorWithRed:245.0/255.0 green:245.0/255.0 blue:245.0/255.0 alpha:1];
}
+ (UIColor*) dark_accent
{
    return [UIColor colorWithRed:48.0/255.0 green:63.0/255.0 blue:159.0/255.0 alpha:1];
}
+ (UIColor*) light_accent
{
    return [UIColor colorWithRed:197.0/255.0 green:202.0/255.0 blue:233.0/255.0 alpha:1];
}

//ui elements

+ (UIColor*) background
{
    return [UIColor colorWithRed:158.0/255.0 green:158.0/255.0 blue:158.0/255.0 alpha:1];
}
+ (UIColor*) nav_bar
{
    return [UIColor colorWithRed:63.0/255.0 green:81.0/255.0 blue:181.0/255.0 alpha:1];
}
+ (UIColor*) tab_bar
{
    return [UIColor colorWithRed:0.0/255.0 green:0.0/255.0 blue:0.0/255.0 alpha:1];
}
+ (UIColor*) light_button_txt
{
    return [UIColor whiteColor];
}
+ (UIColor*) dark_button_txt
{
    return [UIColor colorWithRed:48.0/255.0 green:63.0/255.0 blue:159.0/255.0 alpha:1];
}
+ (UIColor*) light_bg
{
    return [UIColor whiteColor];
}
+ (UIColor*) light_txt
{
    return [UIColor whiteColor];
}
+ (UIColor*) dark_bg
{
    return [UIColor colorWithRed:97.0/255.0 green:97.0/255.0 blue:97.0/255.0 alpha:1];
}
+ (UIColor*) dark_txt
{
    return [UIColor colorWithRed:33.0/255.0 green:33.0/255.0 blue:33.0/255.0 alpha:1];
}
```
<br><br>
To-do: 找一個好用的side-nav (nav drawer) library <br><br>

Timeline(塗鴉牆)流程與資料結構:<br>
新增一個android studio project (不要用中央數學的去改),app id跟package name改成 com.cmenvi.app Parse的專案也換成cm_envi (已分享權限), 這個是一個環工系的會議要用.<br>

資料結構主要有兩層, Post(貼文)跟Comment(回應), Post有存comments陣列(該Post回文) , Comment也有欄位是post (該回文的母帖文),所以是雙向的資料庫關聯. <br>
Post要用的欄位：content (內文) image (附圖) author/author name (作者) 其他的目前這版沒有要用到 <br>
Comment要用的欄位: content (內文) author/author name (作者) 其他的目前沒要用到 <br>

權限控管為限Person才能新增且回文, 但User可瀏覽 <br>

畫面共三個, 一個清單顯示所有貼文, 點進去貼文全文+下面清單列出回文+最底下可新增回文, 第三個是新增貼文的畫面, 可打字以及選擇新增照片/選擇現有照片. 概念圖請見下面圖片 <br>

![](http://colloquium.me/wp-content/uploads/2015/05/Screen-Shot-2015-05-22-at-4.58.04-PM.png)