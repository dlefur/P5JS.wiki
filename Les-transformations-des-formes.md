Vidéo : [https://youtu.be/o9sgjuh-CBM](https://youtu.be/o9sgjuh-CBM)

Vidéo : [https://youtu.be/pkHZTWOoTLM](https://youtu.be/pkHZTWOoTLM)

Lien vers le code ci-dessous : [https://editor.p5js.org/dlefur@gmail.com/sketches/hQQvbPmA1](https://editor.p5js.org/dlefur@gmail.com/sketches/hQQvbPmA1)


```javascript
let x=0;   // pour la translation horizontale du rectangle
let ang=0; // pour la rotation de l'ellipse
let k=1;   // pour l'échelle de l'ellipse


function setup() {
  createCanvas(400, 400);
  stroke(2);
  fill(0,50,200);
  rectMode(CENTER);
  angleMode(DEGREES);
}

function draw() {
  background(220);
	
  //animation du rectangle
  push();
  translate(x,100);
  rotate(0);
  scale(2);
  fill(255,0,0);
  rect(0,0,20,10);
  pop();
  x=x+1;
	
  //animation de l'ellipse
  push();
  translate(200,200);
  rotate(ang);
  scale(k);
  ellipse(0,0,100,50);
  pop();
  ang=ang+1;
  k=k*0.996;
}

//fonction lancée au clic de la souris
function mousePressed() {
  x=0;
  ang=0;
  k=1;
}
```