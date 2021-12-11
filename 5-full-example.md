#### Example :

```javascript
var direction = new Swiper()
direction.addContainer(direction.btncontainer)
direction.addMovable(direction.movable)

/*You can position the button where ever you want, using the following code. : */

direction.btncontainer.style.left="35%"
direction.btncontainer.style.top="360px"

setInterval(swipe,400/3)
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
