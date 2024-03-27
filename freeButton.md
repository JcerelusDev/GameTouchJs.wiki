### What is freeButton ?
As its name described it , this button can be use for any action in game it is free ,but there are certain rules .

If your game is a side scroller as i mentioned earlier you can create the jump button using freeButton.

#### How to create freeButton ?

freeButton constructor expect :

1.- id

2.- imagesrc // image's path

3.- opacity

new freeButton(id,imageSrc,opacity)

##### Example for side scroller jump button :

```javascript

let jumpbtn = new freeButton("jump")
  jumpbtn.container.style.top ="145px";
  jumpbtn.container.style.left ="345px";
  jumpbtn.container.onclick = jump

```
It is important to give the id of jump to that specific button so it may be treated as a jump button.

##### Other freeButton :
```javascript
 let firebtn = new freeButton(null,"feux.png",1)
  firebtn.container.style.left ="245px";
  firebtn.container.style.top ="200px";
  firebtn.image.style.marginTop="8px"

```

##### What is the need of opacity ?

There are some actions that might be default to the player, but there are others that the player may own related to its performance those buttons will be activated and then deactivated after a while.

If the button opacity <=0.3 
button trigger disabled
Else
button trigger enabled.

All of that is up to the developer.

#### new Update

freeButton has a new method called setLetter,
it is used to create but like A , B the same as in game boy.
Remember you can create as many as you need depending
 and your game play and design,you can use any letter, the letter doesn't
 matter because only the event attach to the button is important to decide which action to perform,
 in this case freeButton should have no parameter

#### Example
```javascript
let jumpBtn = new freeButton()
     jumpBtn.setLetter("A") // the chosen letter
     jumpBtn.container.style.left="85%" // X position of your choice
     jumpBtn.container.style.top="72%" // Y position of your choice

// attach event
jumpBtn.onclick = jump

function jump(){
// your code
}

```



