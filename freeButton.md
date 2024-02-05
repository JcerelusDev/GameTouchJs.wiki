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
It is important to give the id of jump to that specific button so it nay be treated as a jump button.

