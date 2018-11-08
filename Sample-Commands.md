**== LOGIN/LOGOUT FEATURE ==**

login n/Alex Yeoh pass/password

**== FIND USER FEATURE ==**

findUser 87438807

findUser Bernice

findUser n/Bernice p/87438807

**== EVENT AND POLL FEATURE ==**

addEvent n/NUS Tennis Lunch a/ NUS

selectEvent 1

setDate d/12-12-2018

setTime t1/12:00 t2/13:00

addPoll n/ Makan Where 

addOption i/ 1 o/ Techno

addOption i/ 1 o/ Fine Food

vote i/1 o/Techno

**== SCHEDULE FEATURE ==**

editUser 1 tt/ http://modsn.us/H4v8s

editUser 2 tt/ http://modsn.us/lFDH3

editUser 1 su/ monday 0000

maxSchedule 1 2 sl/0800-0900

addUser n/John Doe p/98765432 e/johnd@example.com a/311, Clementi Ave 2, #02-25 tt/http://modsn.us/H4v8s t/friends t/owesMoney pass/password

login n/John Doe pass/password

joinEvent 1

addTimePoll d1/12-12-2018 d2/13-12-2018

displayPoll 1

findEvent d/12-12-2018 pn/Alex Yeoh

findEventByTime d/12-12-2018 t1/12:00 t2/13:45

**== FRIEND FEATURE ==**

- Explain the minor enhancements: interest to represent users’ interests, tags to represent users’ groups that he/she is affiliated with
- Explain how addFriend command works, both indexes must be specified...etc

addFriend 1,1

addFriend 1,100

addFriend 0,1

addFriend 1,2

addFriend 1,2

- Explain that if the friend of Alex changes his attributes, such as name, the friend list of Alex will reflect the change, same if the friend is deleted from the contact list

editUser 2 n/Bernice Tan

editUser 2 n/Bernice Yu

addUser n/TEST p/91111111 e/TEST@hotmail.com a/NUS SUC pass/password

addFriend 1,7

deleteUser 7

deleteFriend 1,2

deleteFriend 1,2

- Show that users can identify friends with similar interests to add through the suggestFriendsByInterests command

addUser n/TEST p/91111111 e/TEST@hotmail.com a/NUS SOC pass/password i/study i/tennis

suggestFriendsByInterests 1


**== LOGIN/LOGOUT FEATURE ==**
logout