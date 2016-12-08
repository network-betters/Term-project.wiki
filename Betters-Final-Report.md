## _1. Goal_
* People will get various knowledge from "Betters".
* People will feel excited feeling by solving quiz game.

## _2. Protocol_
#### From Client
* ENTER [ROOM_ID] - Client enter the room that has room_id.
* PRACTICE - Practice problem
* EXIT - Client exit the room.
* MESSAGE - Client type message.
#### From Server
* LOGIN [userName] - Client success for login using userName.
* SUBMIT - Client type duplicated userName.
* ENTERED - Client success for entering the room.
* FAILED - Client fail for entering the room.
* MESSAGE [userName: message] - Server send message for client.
* RAISE - Client finish betting.
* DONE - Whole client finish betting.
* CALL - Client finish extra betting.
* WAIT - Waiting for other client betting.

## _3. Class of Code_
* Client - Connect to server with socket. This class has information of user and show GUI.
* DataBox - Store information of client and room
* Login_User - Login GUI
* MainManu - Main menu GUI
* Quiz - Quiz game GUI
* NotBetting - GUI of client who wait for betting.
* Room - Setting by server with topic and quiz type. This class has Data of game and user list.
* Server - Server system of Betters. It makes room and communicates with client.
* Problem - Store problem, answer and example.
* ProblemDao - Access database of server, take information of quiz.

## _4. GUI_
* Login

![](https://cloud.githubusercontent.com/assets/23094883/20997239/0855a4d4-bd47-11e6-819a-9fc3867eeed4.JPG)
* Mainmenu

![](https://cloud.githubusercontent.com/assets/23094883/20997247/1880fdae-bd47-11e6-85ba-dc5a9bce672f.JPG)
* Quiz

![](https://cloud.githubusercontent.com/assets/23094883/20997253/2c50332c-bd47-11e6-8508-c611d3b7175a.JPG)

## _5. Mechanism_
1. 