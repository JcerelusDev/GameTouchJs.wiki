##### How to use swiperJs
To use swiperJs you need to initialize the (new Swiper) method.
```javascript
const direction = new Swiper()
```



##### Example :

```javascript
var direction = new Swiper()
direction.addContainer(direction.btncontainer)
direction.addMovable(direction.movable)

direction.btncontainer.style.left="35%"
direction.btncontainer.style.top="360px"



function moveit(){
if(left){
console.log("left")

}

if(right){
console.log("right")
}


if(up){
console.log("up")
}

if(down){
console.log("down")
}

}

```
