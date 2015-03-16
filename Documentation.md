# LCD

Pour l'utilisation du LCD il vaut mieux se référencer à la documentation du LCD directement plutôt que celle du robot.

## Écrire du texte

par exemple :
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
