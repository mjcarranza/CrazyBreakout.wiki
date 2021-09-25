## For client:
We used threads for the connection between client and server, this way the server can listen diferent clients apart. We also used threads in the client for the game not to be stucked at run time. For the connection with the server we implemented an algorithm which allows being in a constant communication. This is shown with the next code fragment:
```cpp
void Game::connecting(){

    // Connecting to the server.
    client = new Client();
    pthread_t hiloClient;
    pthread_create(&hiloClient,0,clientRun,nullptr);
    pthread_detach(hiloClient);

    while (true){
        string json;
        //cin>>json;
        if (json == "close"){
            break;
        }
        client->setMessage(json.c_str());
        break;
    }
    delete client;
}
```
We implemented an algorithm for visualizing each component of the game in a user interface and it allows to remove components whenever a ball hits a block. A simplified visualization of this is the following:
```cpp
scene = new QGraphicsScene(0,0,795,600);
.
.
setScene(scene);
.
.
.
// create a ball
Ball* ball = new Ball();
ball->setPos(200,500);
scene->addItem(ball);
// create a paddle 
Paddle* paddle = new Paddle();
paddle->setPos(150,575);
scene->addItem(paddle);
paddle->grabMouse();

// create the blocks grid
for (int i=0; i < totalFil; i++) {
    py = 50 + advY;
    totalCol = 12;
    for (int j=0; j<totalCol; j++) {
        random = randomNumber();
        if(random <= 1){
            if(totalCommon != 0){
                CommonBlk *cblks = new CommonBlk();
                cblks->setPos(10+advX,py);
                scene->addItem(cblks);
                totalCommon--;
                advX += 65;
            }
        }
        .
        .
        .
}
```
For each component we have created its respective class, this whenever it is necessary the method in the Game class creates a new object without compromising the ones created before.

