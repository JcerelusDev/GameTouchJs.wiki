##### What is gametouchJs ?
This is a lightweight javascript library for developers who want to make mobile game .

##### Type of button :

1.- Joystick

2.- crossButton

3.- freeButton


##### Joystick
```javascript
let controller = new Joystick()
controller.addContainer(controller.btncontainer)
controller.addMovable(controller.movable)
controller.btncontainer.style.left="35%"
controller.btncontainer.style.top="420px"


```
You can place the controller wherever you like

That button has four boolean :

moveLeft 

moveRight

moveUp

moveDown

In your update function
check each of them to move the player
