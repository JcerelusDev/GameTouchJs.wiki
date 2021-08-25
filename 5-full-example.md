#### Example :

```javascript
var direction = new Swiper()
direction.addContainer(direction.btncontainer)
direction.addMovable(direction.movable)

/*You can position the button where ever yo want using the following code */

direction.btncontainer.style.left="35%"
direction.btncontainer.style.top="360px"


function moveit(){
if(left){
console.log("goLeft")

}

if(right){
console.log("goRight")
}


if(up){
console.log("goUp")
}

if(down){
console.log("goDown")
}

}

```
