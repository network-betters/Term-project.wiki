#**"Betters" management page**

## _Member List_
* Kang Hyeong Dong (fire7009@naver.com)
* Lee Won Sang (harryandws@gmail.com)
* Kim You Min (dbals2007@naver.com)

## _Goal_
* Knowledge - People will get various knowledge by solving interesting quiz game. 
* Entertainment - Point system will enforce interesting and exciting feeling for user.

## _Contents_
* When user connect with server, user will take point. When user leaves the server, that point will be losted.
* Quiz will be started when all client in the room is ready.
* Minimum raise point will be set by quiz type.
* Client can choice 'die' when client isn't confident in sub-topic.
* Maximum betting amount is set by lowest point client.
* Server gives practice quiz for no-point client. If client solves quiz, server gives small amount point. But if client is wrong, losing small amount point.
* Login and Rank system - direction of improvement
* Our application uses database for storing information about quiz and answer.
* Chatting system can just chat and be used psychological warfare and submit answer.

## _Key Feature_
* User can bet points on quiz game, like a gamble. And betting system makes communication between server and client more dynamically.
* User can choice various quiz type, such as speed quiz, flash quiz, basic quiz etc.
* We make own rule for application.

## _Required Technology_
* Database system
* Java Socket Programming
* Java Swing GUI
* Multithread system for each topic

## _Role of each Member_
* Kang hyung dong - Proposal presentation, implementing server side.
* Kim You Min - Management of GitHub and Wiki page, implementing client side and swing GUI.
* Lee Won Sang - Final presentation, Implementing database using spring framework and server side.

## _Class of Code_
* Client - Connect to server with socket. This class has information of user and show GUI.
* DataBox - Store information of client and room
* Login_User - Login GUI
* MainManu - Main menu GUI
* Quiz - Quiz game GUI
* Room - Setting by server with topic and quiz type. This class has Data of game and user list.
* Server - Server system of Betters. It makes room and communicates with client.
* Problem - Store problem, answer and example.
* ProblemDao - Access database of server, take information of quiz.

## _Time Line_
![](https://cloud.githubusercontent.com/assets/23094883/19766651/ff69ac40-9c89-11e6-8c94-ecc989cd5c9c.png)