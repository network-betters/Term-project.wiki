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
* START - Game is started.
* RAISE - Client finish betting.
* DONE - Whole client finish betting.
* CALL - Client finish extra betting.
* WAIT - Waiting for other client betting.
* WIN - Notice one of the client is winner.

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
* Betting

![](https://cloud.githubusercontent.com/assets/23094883/21010781/5bba8014-bd91-11e6-9497-d69cebc14afb.JPG)
* Call

![](https://cloud.githubusercontent.com/assets/23094883/21010802/69944f26-bd91-11e6-91bb-13eccd15a57f.JPG)
## _5. Scenario_
1. Client connect with server using socket. If nickname is unique, client can be connected. If nickname is duplicated or empty, server send "SUBMIT" protocol message and show warning pop-up.
2. If Client connect with server successful, server send "LOGIN [userName]" protocol message.
3. Client will chose room. Then client send "ENTER [room_id]" protocol message.
4. If client enter the room, server send "ENTERED" protocol message. If not, server send "FAILED" message. And Client's information is stored in databox.
5. If client exit from the room, client send "EXIT" protocol message to server.
6. Client always can chat in the room. Then client send "MESSAGE" protocol message. If server take it, server send "MESSAGE [userName : message]" protocol message to client. Finally client can get message from other client.
7. If whole client click ready button, game will be started. Server send "STARTED" protocol message to client.
8. Then server show subtopic and client have to bet own point in entrance order. When one of the client is betting, other clients get "WAIT" protocol message from server, and server send broadcast message to client.
9. If all clients finish first betting, client select do or die on second betting that has extra point.
10. Finally, all clients finish second betting, server send "DONE" protocol message to client. And showing problem to client.
11. If one of the client guess the answer, server send "WIN" protocol message to all client. Winner client get cumulative point, and other client lose the point. Finally, all client is released from the room.

## _6. Role of Member_
* Kang hyoung dong - Design of GUI and enter the problem in database.
* Kim you min - Implement client and apply design on GUI.
* Lee won sang - Implement server and construct database.