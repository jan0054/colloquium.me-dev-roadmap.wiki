Android app updates and info are posted here. <br><br>
```
compile 'com.parse.bolts:bolts-android:1.+'
    compile fileTree(dir: 'libs', include: 'Parse-*.jar')
    compile 'com.android.support:support-v13:21.0.+'
```
<br>
使用者註冊流程改動for 1.5/1.7 (中央數學&台大kknn環工): <br>
使用者註冊或登入後(新User), 如果他的email沒有跟Person配對到, 原本會出現"很抱歉你在研討會名單上, 無法使用社交功能blahblah...", 這個部分改成 "Hello, if you are an event attendee, please confirm using the button below. You can then access the social features of this app." (您好, 如果您是研討會與會人士, 請填寫基本資料後在下方使用 "我是與會者" 按鈕確認) <br>
下面提供三個文字輸入欄位分別提供輸入first_name, last_name, institution. 按"我是與會者"之後, 先檢查這三個欄位都有填寫, 然後執行下面這個function <br><br>
```
        PFUser *cur_user = [PFUser currentUser];
        NSString *email = cur_user[@"email"];
        cur_user[@"is_person"] = @1;
        cur_user[@"chat_status"] = @1;
        PFObject *person = [PFObject objectWithClassName:@"Person"];
        person[@"user"] = cur_user;
        person[@"is_user"] = @1;
        person[@"chat_status"] = @1;
        person[@"email"] = email;
        person[@"first_name"] = self.first_name_input.text;
        person[@"last_name"] = self.last_name_input.text;
        person[@"institution"] = self.institution_input.text;
        //after completion, call the method to close signup view and go to user options view
        [person saveInBackgroundWithBlock:^(BOOL succeeded, NSError *error) {
            if (succeeded)
            {
                NSLog(@"new person created successfully");
                cur_user[@"person"] = person;
                [cur_user saveInBackground];
                [self process_info]; //重新整理畫面, 換回與會者設定chat/email隱私權的那頁
            }
            else
            {
                NSLog(@"new person creation error");
            }
        }];
```
