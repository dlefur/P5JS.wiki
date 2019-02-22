### Vidéos : 
* [https://youtu.be/1Osb_iGDdjk](https://youtu.be/1Osb_iGDdjk)
* [https://youtu.be/r2S7j54I68c](https://youtu.be/r2S7j54I68c)

### Un exemple

Lien vers l'exemple suivant : [https://editor.p5js.org/dlefur@gmail.com/sketches/oxLCKZ_3d](https://editor.p5js.org/dlefur@gmail.com/sketches/oxLCKZ_3d)

```javascript
let k=1; // coefficient du sens 
let r=25; //rayon de la balle
let x=r; // déplacement horizontale

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  // test si la balle sort à droite
  if (x>width-r){
    k=-1;
  }
  // test si la balle sort à gauche
  if (x<r) {
    k=1;
  }
  x=x+k*5;
	
  translate(x,200);
  ellipse(0,0,2*r,2*r);
}
```