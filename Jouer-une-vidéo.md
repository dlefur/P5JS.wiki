### Deux façons très différentes

* On peut choisir de jouer une vidéo sans se servir du canvas.
* On peut préférer d'afficher la vidéo image par image dans le canvas, ce qui donne plus de possibilités.

### Exemple de lecture directe (sans canvas)

* Le lien : [https://editor.p5js.org/dlefur@gmail.com/sketches/Cdw2yaFbG](https://editor.p5js.org/dlefur@gmail.com/sketches/Cdw2yaFbG)
* Le code : 

```javascript
let videoCafe;

function preload() {
	//videoCafe=createVideo("Videos/CoffeeCup-480.mp4");
	videoCafe=createVideo("Videos/CoffeeCup-240.mp4");
}

function setup() {
	let par=createP("Une tasse vide.");
	videoCafe.speed(1);
	videoCafe.showControls();
	//videoCafe.hideControls();
	//videoCafe.play();
	videoCafe.addCue(4,debutVersement);
	videoCafe.addCue(20,finVersement);
	
}

function debutVersement() {
	createP("On commence à verser le café.");
}


function finVersement() {
	createP("La tasse est pleine !");
}

```

### Exemple d'utilisation du canvas
* Le lien : [https://editor.p5js.org/dlefur@gmail.com/sketches/f1VTvs5rd](https://editor.p5js.org/dlefur@gmail.com/sketches/f1VTvs5rd)
* Le code : 

```javascript
let videoCafe;

function preload() {
	videoCafe=createVideo("Videos/CoffeeCup.mp4");
}

function setup() {
	createCanvas(427,240);
	videoCafe.speed(1);
	videoCafe.play();
	videoCafe.hide();
}

function draw() {
	background(220);
	image(videoCafe,0,0,width/2,height/2);
	image(videoCafe,100,50,width/2,height/2);
	image(videoCafe,200,100,width/2,height/2);
	
}

```
