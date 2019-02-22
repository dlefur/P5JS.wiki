### Vidéo
[https://youtu.be/cnRD9o6odjk](https://youtu.be/cnRD9o6odjk)

### Un exemple

Lien vers l'exemple ci-dessous : [https://editor.p5js.org/dlefur@gmail.com/sketches/VA98XvjMyC](https://editor.p5js.org/dlefur@gmail.com/sketches/VA98XvjMyC)

```javascript
function setup() {
  createCanvas(400, 400);
  rectMode(CENTER);
  frameRate(1);  // On effectue la boucle draw une fois par seconde
}

function draw() {
  //background(220);
  // La boucle : on dessiner 100 carrés
  for (let k=1;k<=100;k++){
  rect(random(width),random(height),20,20);
  }
}
```