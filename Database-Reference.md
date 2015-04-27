# Database Reference
## Tables
* User
* User_Friends
* Event
* Event_Attendees

## User
ID (int), First_Name (Char), Last_Name(Char) is necessary?, Email (Char), Password(Hashed, Char), Latitude (float), Longitude (float), Avatar(Char, name of png file)

#### Questions
* How is Position saved? X,Y coordinates or somehow else?  ----> in Class User as Latitude/Longitude

## User_Friends
Friender_ID (int), Friendee_ID (int), Tracking_Flag (bool, Is this friend allowed to see my position?)

#### Questions
Does a friend-request only become valid when accepted from both ends or can someone add you as a friend and allow you to see their position without you accepting?

## Event
ID (int), Name (char), Description (Text), Position (?), Attendees (int, how many people are here)

## Event_Attendees
User_ID (int), Event_ID (int)