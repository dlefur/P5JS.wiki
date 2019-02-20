### Dessiner des formes

Vidéo : [https://youtu.be/c3TeLi6Ns1E](https://youtu.be/c3TeLi6Ns1E)

L'exemple du code ci-dessous que vous pouvez essayer : [https://editor.p5js.org/dlefur@gmail.com/present/KYq6wOAgu](https://editor.p5js.org/dlefur@gmail.com/sketches/KYq6wOAgu)

``` javascript
// initialisation
function setup() {
  createCanvas(400, 400);  // zone graphique
	background(200);  // arriere plan
	//noStroke();    // pour enlever le contour
	stroke(0,0,255); // couleur du contour
	strokeWeight(3); // épaisseur dest traits
	fill(255,0,200); // couleur de remplissage
	rectMode(CENTER); // pour centrer les rectangles autour de la position
}

// boucle infinie
function draw() {
	rect(mouseX,mouseY,50,50);
}

// fonction appelée quand il y a un clic de souris
function mousePressed() {
	background(200);
}

// fonction appelée quand il y a une touche enfoncée
function keyPressed() {
	fill(random(255),random(255),random(255));
}
```