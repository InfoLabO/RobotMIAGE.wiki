Cette page contient la documentation pour les parties qui ne sont pas correctes ou insuffisantes dans la documentation officielle.


***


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

Pour effacer le texte, je n'ai pas trouvé d'autre solution que de réécrire la même chose par dessus en utilisant la couleur de fond ou tous effacer et réécrire tous ce que l'on voulait garder.

### Afficher une image

Dans la carte SD il faut mettre un fichier au format ``PC bitmap, Windows 3.x format, 128 x 160 x 24``. _(Est ce que n'importe quel format BMP fonctionne ?)_
Le nom du fichier doit être relativement cours. _(Combien de caractères exactement ?)_

Dans le code :
1. Il faut initialiser l'afficher avec [``beginTFT``](http://arduino.cc/en/Reference/RobotBeginLCD) et le lecteur de carte SD avec [``beginSD``](http://arduino.cc/en/Reference/SDbegin) dans la fonction ``setup``
```
Robot.beginTFT();
Robot.beginSD();
```
2. Afficher l'image avec[``drawBMP``](http://arduino.cc/en/Reference/RobotDrawBMP)
```
Robot.drawBMP("logo.bmp", 0, 0);
```

#Utilisation du capteur Ultrason

##Récupérer la distance d'un capteur Ultrason

1. Il faut commencer par identifier les pins que nous avons besoin (celles ci dessous dans notre cas)
```
int rightPin = M0;
int frontRightPin = M1;
int frontPin = M2;
int frontLeftPin = M3;
int leftPin = M4;
int backleftPin = M5;
int backPin = M6;
int backRightPin = M7;
```

2. Ensuite on récupère la valeur du capteur avec [``analogRead``](http://www.arduino.cc/en/Reference/RobotAnalogRead)
```
int sensorValue = Robot.analogRead(frontPin);
```