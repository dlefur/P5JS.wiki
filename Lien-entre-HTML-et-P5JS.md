Vidéo : 

* [https://youtu.be/URSH0QpxKo8](https://youtu.be/URSH0QpxKo8)

### Quelques informations

Chaque projet contient P5JS au moins : 
- un fichier _index.html_ ;
- un fichier _sketch.js_ .

L'entête (_head_) doit contenir : 
- des appels aux librairies de P5JS ;
- un appel à notre fichier javascript (_sketch.js_) ;
- le plus souvent un appel au fichier CSS (_style.css_) .

### Un exemple de fichier _index.html_

Dans cet exemple, les librairies sont chargées depuis internet. On peut aussi le faire localement, en copiant ces fichiers dans son projet.

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.7.3/p5.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.7.3/addons/p5.dom.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.7.3/addons/p5.sound.min.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css">
    <meta charset="utf-8" />
    <script src="sketch.js"></script>
  </head>
  <body>
  </body>
</html>
```