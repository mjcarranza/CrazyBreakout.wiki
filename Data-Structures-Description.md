### For client:
We used the Qt library called QList which is a simple linked list for the management of each block type in order to know which block of a specific type has been collided by the ball and has to be destroyed in the interface. It is posible to see it`s implementation in the ball class code represented as next:
```cpp
void Ball::checkBlckCollision(){
    QList<QGraphicsItem*> cItems = collidingItems();
    QList<QGraphicsItem*> dItems = collidingItems();
    QList<QGraphicsItem*> tItems = collidingItems();
    QList<QGraphicsItem*> iItems = collidingItems();
    QList<QGraphicsItem*> deepItems = collidingItems();

    for (size_t i = 0, n = cItems.size(); i < n; ++i){
        CommonBlk* cblock = dynamic_cast<CommonBlk*>(cItems[i]);
        .
        .
        .
        if (cblock){
            double blockx = cblock->pos().x();
            double blocky = cblock->pos().y();
            .
            .
            .
            // delete block(s)
            game->scene->removeItem(cblock);
            delete cblock;
        }
    }
}
```