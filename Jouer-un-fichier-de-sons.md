### Vidéo : 
* [https://youtu.be/Pn1g1wjxl_0](https://youtu.be/Pn1g1wjxl_0)

### Quelques informations
- Charger un ou plusieurs fichiers demandent du plan. Il faut donc attendre la fin du téléchargement avant de pouvoir l'utiliser.
- Dans un projet, il est préférable de mettre dans un même dossier tous les fichiers sons.

### Un Exemple
- Lien vers l'exemple : [https://editor.p5js.org/dlefur@gmail.com/sketches/h3w9zKJO2](https://editor.p5js.org/dlefur@gmail.com/sketches/h3w9zKJO2)

- Code du fichier sketch.js : 

```javascript
let soundExplosion;
let soundCorrect;
let soundError;
let soundDinosaur;
let soundCat;
let soundCheer;

function preload() {
	soundExplosion=loadSound("Sounds/explosion.wav");
	soundCorrect=loadSound("Sounds/correct.wav");
	soundError=loadSound("Sounds/error.wav");
	soundDinosaur=loadSound("Sounds/dinosaur.mp3");
	soundCat=loadSound("Sounds/cat.mp3");
	soundCheer=loadSound("Sounds/cheer.wav");
}
	

function setup() {
  createCanvas(400, 400);
	//soundCheer.play();
}

function draw() {
  background(220);
}

function mouseClicked() {
	if (mouseX>200) {
		soundCorrect.play();
	}
	else {
		soundError.play();
	}
	
}

function keyPressed() {
  if (keyCode == LEFT_ARROW) {
    soundDinosaur.play();
  }
	if (keyCode == RIGHT_ARROW){
    soundCat.play();
  }
	if (keyCode == UP_ARROW) {
    soundCheer.play();
  }
	if (keyCode == DOWN_ARROW){
    soundExplosion.play();
  }
}


function keyTyped() {
  if (key == "d") {
    soundDinosaur.play();
  }
	if (key == "c"){
    soundCat.play();
  }
	if (key == "a") {
    soundCheer.play();
  }
	if (key == "e"){
    soundExplosion.play();
  }
}

```