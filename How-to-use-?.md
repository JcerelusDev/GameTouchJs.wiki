##### How to use swipperJs
To use swipperJs you need to initialize the (new Swiper) method.


###### addContainer()
That method allows us to build the swiper container.

###### addMovable()

That method allows us to build the swiper button.

where to place the button depends on you.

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
