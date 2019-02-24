### Par défaut

Le canvas vient se mettre en bas de page, ce qui n'est pas forcément ce qu'on faire.

### Comment le placer dans la page ?

Le principe ici retenu est créé dans le fichier _index.html_ une balise _div_ ayant un identifiant qu'on passera au canvas pour lui indiquer quel est son parent.

Ainsi, à l'endroit voulu dans le fichier _index.html_, on placera par exemple : 

```html
  <div id="sketch-holder">
      <!-- Our sketch will go here! -->
  </div>
```

Dans le fichier _sketch.js_, on écrira alors : 

```javascript
function setup() {
  var canvas = createCanvas(100, 100);
 
  // Move the canvas so it’s inside our < div id="sketch-holder"  >.
  canvas.parent('sketch-holder');

}
```

