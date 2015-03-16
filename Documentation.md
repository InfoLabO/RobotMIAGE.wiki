# LCD

Pour l'utilisation du LCD il vaut mieux se référencer à la documentation du LCD directement plutôt que celle du robot.

## Écrire du texte

1. Il faut initialiser l'afficher avec [``beginTFT``](http://arduino.cc/en/Reference/RobotBeginLCD) dans la fonction ``setup``
```
Robot.beginTFT();
```
2. Commencer par définir la couleur d'écriture avec [``stroke``](http://arduino.cc/en/Reference/TFTStroke)
```
Robot.stroke(0,0,255);
```
3. Écrire le texte avec la commande [``text``](http://arduino.cc/en/Reference/TFTText)
```
Robot.text("It works !", 0, 0);
```

### Afficher une image

Dans la carte SD il faut mettre un fichier au format ``PC bitmap, Windows 3.x format, 128 x 160 x 24``
Le nom du fichier doit être relativement cours.

1. Il faut initialiser l'afficher avec [``beginTFT``](http://arduino.cc/en/Reference/RobotBeginLCD) et le lecteur de carte SD avec [``beginSD``](http://arduino.cc/en/Reference/SDbegin) dans la fonction ``setup``
```
Robot.beginTFT();
Robot.beginSD();
```
2. Commencer par définir la couleur d'écriture avec [``stroke``](http://arduino.cc/en/Reference/TFTStroke)
```
Robot.stroke(0,0,255);
```
3. Écrire le texte avec la commande [``text``](http://arduino.cc/en/Reference/TFTText)
```
Robot.text("It works !", 0, 0);
```