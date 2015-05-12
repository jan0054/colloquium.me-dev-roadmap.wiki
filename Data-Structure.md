## Social <br><br>
### Post <br>
Name(string) <br>
*Content(string) <br>
*Date(date) <br>
Image(file) <br>
Attachment(array:file) <br>
*Author(pointer:User) <br>
*Author name(string) <br>
*Comments(relation:Comment) <br><br>

### Comment <br>
*Post(pointer:Post) <br>
Name(string) <br>
*Content(string) <br>
*Date(date) <br>
*Author(pointer:User) <br><br>

### Conversation <br>
*Last_msg(string) <br>
*Last_time(date) <br>
*Participants(relation:User) <br>
Name(string) <br>
*Unread(array:dictionary of user-unread_num) <br><br>

### Chat <br>
*Conversation(pointer:Conversation) <br>
*Author(pointer:User) <br>
*Content(string) <br>
*Read(relation:User) <br><br>

### Forum <br>
Name(string) <br>
*Content(string) <br>
*Author(pointer:User) <br>
*Date(date) <br>
*Source(pointer:event_object) <br><br>

## User <br><br>

### User <br>
*Email(string) <br>
*emailVerified(bool) <br>
*Notifications(number) <br>
Conversations(relation:Conversation) <br>
is_person(number) <br>
Person(pointer:Person) <br>
chat_status(number) <br>
email_status(number) <br>
First_name(string) <br>
Last_name(string) <br><br>

### Person <br>
Email(string) <br>
*First_name(string) <br>
*Last_name(string) <br>
Institution(string) <br>
Title(string) <br>
Link(string) <br>
is_user(number) <br>
User(pointer:User) <br>
chat_status(number) <br>
email_status(number) <br>
debug_status(number) <br>
*Words(array:string) <br>
*Event(pointer:Event) <br><br>

## Event <br><br>

### Attachment <br>
*Name(string) <br>
*File(file) <br>
*Uploader(string) <br>
*Event(pointer:Event) <br><br>

### Location <br>
*Name(string) <br>
*Capacity(number) <br>
*Event(pointer:Event) <br><br>

### Session <br>
*Name(string) <br>
Location(pointer:Location) <br>
Author(pointer:Person) <br>
Attachments(relation:Attachment) <br>
*start_time(date) <br>
*end_time(date) <br>
*Event(pointer:Event) <br><br>

### Talk <br>
*Name(string) <br>
*Content(string) <br>
*Author(pointer:Person) <br>
*Location(pointer:Location) <br>
Attachments(relation:Attachment) <br>
*Location(pointer:Location) <br>
*start_time(date) <br>
*end_time(date) <br>
Session(pointer:Session) <br>
*Words(array:string) <br>
*Event(pointer:Event) <br><br>

### Poster <br>
*Name(string) <br>
*Content(string) <br>
*Author(pointer:Person) <br>
*Location(pointer:Location) <br>
Session(pointer:Session) <br>
*Words(array:string) <br>
*Event(pointer:Event) <br><br>

### Event <br>
*Name(string) <br>
start_time(date) <br>
end_time(date) <br>
*organizer(string) <br>
admin(pointer:User) <br><br>

### Venue <br>
*Name(string) <br>
*Content(string) <br>
*Coord(geopoint) <br>
*Image(file:image) <br>
*Phone(string) <br>
*Address(string) <br>
*Order(number) <br>
*url(string) <br>
*Event(pointer:Event) <br><br>