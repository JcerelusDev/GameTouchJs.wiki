### What is crossButton or  directional button ?
As its name described ot , it is different from the swiper or joystick button, it it is not a circle, but a cross. 

#### How to implement it ?
Its implementation is easier than the swiper one, because only one line of code will provide you the button, but for desired position you may use additional code same as swiper.

```javascript
let directionals = new crossButton()
```

#### How To position the container ?
Depending on your need you can place it wherever you want, just adjust the px

```javascript
directionals.container.style.top="100px";
directionals.container.style.left=0;

```

#### What if i am making a side scroller where i don't need four direction ?

##### You can only keep left and right button

``` javascript
directionals.container.children[2].style.display="none"; // for up
directionals.container.children[3].style.display="none"; //for down

```

You can also keep the up arrow then use it as the jump button, reposition the button via javascript then attach jump event to it.

#### Example :
``` javascript
directionals.container.children[2].style.left = x pixel; 
directionals.container.children[2].style.top = y pixel; // for up
directionals.container.children[3].style.display="none"; for down

//attach event

directionals.container.children[2].onclick = jump;

function jump(){
.... Your code
}

```

#### How to access those buttons in order to know which one is pressed ?

We have four booleans available :

1.- arrowL

2.- arrowR

3.- arrowU

4.- arrowD

In your update function do as follow :
```javascript
function update(){
if(arrowL){
 left()
}

if(arrowR){
 right()
}

if(arrowU){
 up()
}

if(arrowD){
 down()
}
}
setInterval(update,1000/60)
```

