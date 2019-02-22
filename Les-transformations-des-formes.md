### Vidéos :
* [https://youtu.be/o9sgjuh-CBM](https://youtu.be/o9sgjuh-CBM)
* [https://youtu.be/pkHZTWOoTLM](https://youtu.be/pkHZTWOoTLM)

### Le principe

Le plus simple consiste à définir une forme **autour du point (0,0)**. En effet, la rotation ou le facteur d'échelle se font autour de ce point. On peut donc en dernier lien placer l'objet par une translation. Enfin, on protège les autres éléments en se servant les instruction **push** et **pop**. 

On a donc intérêt à utiliser les instructions dans cet ordre : 
```javascript
push();
translate(x,y); // on l'écrit en premier mais elle s'exécute en dernier !!!!
rotate(ang);
scale(k);
...la forme...
pop();
```

À noter que si on place dans le bloc  **push/pop** des instructions sur les paramètres de tracés (fill, stroke, ...), ceux-ci ne s'appliqueront que dans ce bloc.

### Un exemple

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