#### Welcome to the swipeJs wiki!

#### swipperJs 
is a lightweight library designed to create
a swipped button with fewer lines of codes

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
