Post <br>
Title(string) <br>
*Content(string) <br>
*Date(date) <br>
Image(file) <br>
Attachment(array:file) <br>
*Author(pointer:User) <br>
*Author name(string) <br>
*Comments(relation:Comment) <br><br>

Comment <br>
*Post(pointer:Post)
Title(string) <br>
*Content(string) <br>
*Date(date) <br>
*Author(pointer:User) <br><br>

Conversation <br>
*Last_msg(string) <br>
*Last_time(date) <br>
*Participants(relation:User) <br>
Title(string) <br>
*Unread(array:dictionary of user-unread_num) <br><br>

Chat <br>
*Conversation(pointer:Conversation) <br>
*Author(pointer:User) <br>
*Content(string) <br>
*Read(relation:User) <br><br>

Forum <br>
Title(string) <br>
*Content(string) <br>
*Author(pointer:User) <br>
*Date(date) <br>
*Source(pointer:event_object) <br><br>

