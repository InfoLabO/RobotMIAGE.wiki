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

Il faut commencer par identifier les pins que nous avons besoin (celles ci dessous dans notre cas)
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

Ensuite on récupère la valeur du capteur avec [``analogRead``](http://www.arduino.cc/en/Reference/RobotAnalogRead)
```
int sensorValue = Robot.analogRead(frontPin);
```

#Exemple code PID ARDUINO
```
/**
* Asservissement d'un moteur à l'aide d'un régulateur PID
* Avril 2012 - Black Templar
*/
 
#include    // http://arduino.cc/playground/Code/SimpleTimer
#define _DEBUG false
 
SimpleTimer timer;                 // Timer pour échantillonnage
const int _MOTEUR =  9;            // Digital pin pour commande moteur
unsigned int tick_codeuse = 0;     // Compteur de tick de la codeuse
int cmd = 0;                       // Commande du moteur
 
const int frequence_echantillonnage = 50;  // Fréquence du pid
const int rapport_reducteur = 29;          // Rapport entre le nombre de tours de l'arbre moteur et de la roue
const int tick_par_tour_codeuse = 32;      // Nombre de tick codeuse par tour de l'arbre moteur
 
float consigne_moteur_nombre_tours_par_seconde = 5.;  //  Nombre de tours de roue par seconde
 
float erreur_precedente = consigne_moteur_nombre_tours_par_seconde;
float somme_erreur = 0;   // Somme des erreurs pour l'intégrateur
float kp = 300;           // Coefficient proportionnel
float ki = 5.5;           // Coefficient intégrateur
float kd = 100;           // Coefficient dérivateur
 
/* Routine d'initialisation */
void setup() {
    Serial.begin(115200);         // Initialisation port COM
    pinMode(_MOTEUR, OUTPUT);     // Sortie moteur
    analogWrite(_MOTEUR, 255);    // Sortie moteur à 0
 
    delay(5000);                  // Pause de 5 sec pour laisser le temps au moteur de s'arréter si celui-ci est en marche
 
    attachInterrupt(0, compteur, CHANGE);    // Interruption sur tick de la codeuse (interruption 0 = pin2 arduino mega)
    timer.setInterval(1000/frequence_echantillonnage, asservissement);  // Interruption pour calcul du PID et asservissement
}
 
/* Fonction principale */
void loop(){
    timer.run();
    delay(10);
}
 
/* Interruption sur tick de la codeuse */
void compteur(){
    tick_codeuse++;  // On incrémente le nombre de tick de la codeuse
}
 
/* Interruption pour calcul du PID */
void asservissement()
{
    // Réinitialisation du nombre de tick de la codeuse
    int tick = tick_codeuse;
    tick_codeuse=0;
 
    // Calcul des erreurs
    int frequence_codeuse = frequence_echantillonnage*tick;
    float nb_tour_par_sec = (float)frequence_codeuse/(float)tick_par_tour_codeuse/(float)rapport_reducteur;
    float erreur = consigne_moteur_nombre_tours_par_seconde - nb_tour_par_sec;
    somme_erreur += erreur;
    float delta_erreur = erreur-erreur_precedente;
    erreur_precedente = erreur;
 
    // PID : calcul de la commande
    cmd = kp*erreur + ki*somme_erreur + kd*delta_erreur;
 
    // Normalisation et contrôle du moteur
    if(cmd < 0) cmd=0;
    else if(cmd > 255) cmd = 255;
    analogWrite(_MOTEUR, 255-cmd);
 
    // DEBUG
    if(_DEBUG)  Serial.println(nb_tour_par_sec,8);
}

```

##PID LIBRARY ON ARDUINO
https://github.com/br3ttb/Arduino-PID-Library/
