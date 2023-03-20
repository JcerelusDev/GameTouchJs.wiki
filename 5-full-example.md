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
player.x-= player.vx

}

if(moveRight){
player.x+= player.vx
}


if(moveUp){
player.y-= player.vy
}

if(moveDown){
player.y+= player.vy
}

}

```
Call swipe in your update function.