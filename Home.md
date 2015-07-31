General updates are posted on this page, for details, visit the iOS, Android, UI, website, management and features pages.
<br><br>
to-do: 有一種情況是使用者先follow了好幾個event, 之後才建立帳號去sign-up, 這時候要處理的是把手機local端的event資料存到cloud上
<br><br>
考慮中：User下的is_person跟person(pointer)考慮廢棄, 因為cloud code不能寫User的資料...(update: 其實可以, 有一個類似sudo的指令, 但亂用其實不太好)<br><br>
新User preference設定頁面： <br>
first name (文字輸入) -> Parse-User-first_name (必填) <br>
last name (文字輸入) -> Parse-User-last_name  (必填) <br>
institution (文字輸入) -> Parse-User-institution (非必填) <br>
link (文字輸入) -> Parse-User-link (非必填) <br>
email是否開放 (switch開關) -> Parse-User-email_status 0或1 (預設0) <br>
chat是否開放 (switch開關) -> Parse-User-chat_status 0或1 (預設1) <br>
活動推播通知(新聞)是否開放 (switch開關) -> Parse-User-event_status 0或1 (預設1) <br>
之後可考慮做成每個活動獨立設定是否推播主辦單位通知, 但目前先統一處理 <br><br>

這些欄位都會用cloud code同步寫到 Parse-Person以方便查詢
