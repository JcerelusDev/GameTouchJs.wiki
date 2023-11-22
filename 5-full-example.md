#### Example :

```javascript
var direction = new Swiper()
direction.addContainer(direction.btncontainer)
direction.addMovable(direction.movable)

/*You can position the button whereever you want, using the following code : */

direction.btncontainer.style.left="35%"
direction.btncontainer.style.top="360px"


function swipe(){
if(moveLeft){
player.vx = - 1 // velocity x
player.x+= player.vx

}

if(moveRight){
player.vx = 1
player.x+= player.vx
}


if(moveUp){
player.vy = -1 // velocity y
player.y+= player.vy
}

if(moveDown){
player.vy = 1
player.y+= player.vy
}

}

```
Call swipe in your update function.