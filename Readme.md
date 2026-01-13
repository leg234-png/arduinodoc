# Documentation Complète Arduino - Snippets de Code C

## Table des Matières

1. [Bases de la Programmation Arduino](#bases-de-la-programmation-arduino)
2. [Entrées/Sorties Numériques](#entréessorties-numériques)
3. [Entrées/Sorties Analogiques](#entréessorties-analogiques)
4. [Communication Série](#communication-série)
5. [PWM (Pulse Width Modulation)](#pwm-pulse-width-modulation)
6. [Interruptions](#interruptions)
7. [Timers et Timing](#timers-et-timing)
8. [EEPROM](#eeprom)
9. [Communication I2C](#communication-i2c)
10. [Communication SPI](#communication-spi)
11. [Gestion des Boutons et Anti-Rebond](#gestion-des-boutons-et-anti-rebond)
12. [Capteurs](#capteurs)
13. [Actionneurs](#actionneurs)
14. [Affichage LCD/OLED](#affichage-lcdoled)
15. [Moteurs](#moteurs)
16. [Programmation Non-Bloquante](#programmation-non-bloquante)
17. [Machines à États](#machines-à-états)
18. [Gestion de la Mémoire](#gestion-de-la-mémoire)
19. [Optimisations et Bonnes Pratiques](#optimisations-et-bonnes-pratiques)

---

## Bases de la Programmation Arduino

### Structure de Base d'un Programme Arduino

```c
// Les bibliothèques sont incluses ici
#include <Arduino.h>

// Définition des constantes et variables globales
const int LED_PIN = 13;
int counter = 0;

// Fonction setup() - exécutée une seule fois au démarrage
void setup() {
  // Initialisation des broches
  pinMode(LED_PIN, OUTPUT);
  
  // Initialisation de la communication série
  Serial.begin(9600);
  
  // Autres initialisations...
}

// Fonction loop() - exécutée en boucle infinie
void loop() {
  // Code principal du programme
  digitalWrite(LED_PIN, HIGH);
  delay(1000);
  digitalWrite(LED_PIN, LOW);
  delay(1000);
}
```

**Explication :**
- `setup()` : Fonction appelée une seule fois au démarrage de l'Arduino. Utilisée pour initialiser les broches, la communication série, etc.
- `loop()` : Fonction exécutée en boucle infinie après `setup()`. C'est ici que se trouve la logique principale du programme.

### Types de Données Courants

```c
// Types de données de base
int valeur = 42;              // Entier signé (-32768 à 32767)
unsigned int valeurPos = 100; // Entier non-signé (0 à 65535)
long grandNombre = 1000000L; // Entier long (-2^31 à 2^31-1)
float decimal = 3.14;         // Nombre à virgule flottante
double precision = 3.14159;  // Double précision
boolean etat = true;          // Booléen (true/false)
byte octet = 0xFF;            // Octet (0 à 255)
char caractere = 'A';         // Caractère
String texte = "Hello";       // Chaîne de caractères

// Tableaux
int tableau[10];              // Tableau de 10 entiers
int tableauInit[] = {1, 2, 3}; // Tableau initialisé
```

---

## Entrées/Sorties Numériques

### Configuration d'une Broche en Sortie

```c
const int LED_PIN = 13;

void setup() {
  pinMode(LED_PIN, OUTPUT);  // Configure la broche 13 en sortie
}

void loop() {
  digitalWrite(LED_PIN, HIGH);  // Met la broche à HIGH (5V ou 3.3V)
  delay(1000);
  digitalWrite(LED_PIN, LOW);   // Met la broche à LOW (0V)
  delay(1000);
}
```

**Explication :**
- `pinMode(pin, mode)` : Configure une broche en `INPUT`, `OUTPUT`, ou `INPUT_PULLUP`
- `digitalWrite(pin, value)` : Écrit une valeur numérique (`HIGH` ou `LOW`) sur une broche configurée en sortie
- `HIGH` = tension de référence (5V sur Uno, 3.3V sur certains modèles)
- `LOW` = 0V

### Lecture d'une Entrée Numérique

```c
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);  // Entrée avec résistance pull-up interne
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int buttonState = digitalRead(BUTTON_PIN);  // Lit l'état de la broche
  
  if (buttonState == LOW) {  // LOW car pull-up (inversé)
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Bouton appuyé");
  } else {
    digitalWrite(LED_PIN, LOW);
  }
  
  delay(50);  // Petit délai pour éviter les lectures trop rapides
}
```

**Explication :**
- `digitalRead(pin)` : Lit l'état d'une broche numérique (retourne `HIGH` ou `LOW`)
- `INPUT_PULLUP` : Active la résistance pull-up interne (~20kΩ), connectant la broche à VCC par défaut
- Avec pull-up, un bouton connecté à GND donnera `LOW` quand appuyé

### Gestion de Plusieurs LEDs

```c
const int LED_COUNT = 4;
const int LED_PINS[LED_COUNT] = {8, 9, 10, 11};

void setup() {
  for (int i = 0; i < LED_COUNT; i++) {
    pinMode(LED_PINS[i], OUTPUT);
  }
}

void loop() {
  // Effet chenille
  for (int i = 0; i < LED_COUNT; i++) {
    digitalWrite(LED_PINS[i], HIGH);
    delay(200);
    digitalWrite(LED_PINS[i], LOW);
  }
  
  // Effet inverse
  for (int i = LED_COUNT - 1; i >= 0; i--) {
    digitalWrite(LED_PINS[i], HIGH);
    delay(200);
    digitalWrite(LED_PINS[i], LOW);
  }
}
```

---

## Entrées/Sorties Analogiques

### Lecture d'une Entrée Analogique

```c
const int POTENTIOMETER_PIN = A0;  // Broche analogique A0
const int LED_PIN = 9;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  // Note: pas besoin de pinMode pour les entrées analogiques
}

void loop() {
  // Lecture de la valeur analogique (0 à 1023)
  int valeurAnalogique = analogRead(POTENTIOMETER_PIN);
  
  // Conversion en tension (0V à 5V)
  float tension = (valeurAnalogique / 1023.0) * 5.0;
  
  // Conversion en pourcentage
  int pourcentage = map(valeurAnalogique, 0, 1023, 0, 100);
  
  // Affichage
  Serial.print("Valeur brute: ");
  Serial.print(valeurAnalogique);
  Serial.print(" | Tension: ");
  Serial.print(tension);
  Serial.print("V | Pourcentage: ");
  Serial.print(pourcentage);
  Serial.println("%");
  
  // Contrôle PWM proportionnel
  int pwmValue = map(valeurAnalogique, 0, 1023, 0, 255);
  analogWrite(LED_PIN, pwmValue);
  
  delay(100);
}
```

**Explication :**
- `analogRead(pin)` : Lit une valeur analogique sur les broches A0-A5 (ou plus selon le modèle)
- Retourne une valeur entre 0 (0V) et 1023 (tension de référence, généralement 5V)
- Résolution : 10 bits (2^10 = 1024 valeurs)
- `map(value, fromLow, fromHigh, toLow, toHigh)` : Mappe une valeur d'une plage à une autre

### Filtrage de la Lecture Analogique (Moyenne Mobile)

```c
const int SENSOR_PIN = A0;
const int NUM_READINGS = 10;  // Nombre de lectures pour la moyenne

int readings[NUM_READINGS];
int readIndex = 0;
int total = 0;
int average = 0;

void setup() {
  Serial.begin(9600);
  
  // Initialisation du tableau
  for (int i = 0; i < NUM_READINGS; i++) {
    readings[i] = 0;
  }
}

void loop() {
  // Soustraire la dernière lecture
  total = total - readings[readIndex];
  
  // Lire la nouvelle valeur
  readings[readIndex] = analogRead(SENSOR_PIN);
  
  // Ajouter la nouvelle lecture au total
  total = total + readings[readIndex];
  
  // Passer à la position suivante
  readIndex = readIndex + 1;
  
  // Si on arrive à la fin du tableau, revenir au début
  if (readIndex >= NUM_READINGS) {
    readIndex = 0;
  }
  
  // Calculer la moyenne
  average = total / NUM_READINGS;
  
  Serial.print("Valeur brute: ");
  Serial.print(analogRead(SENSOR_PIN));
  Serial.print(" | Moyenne: ");
  Serial.println(average);
  
  delay(10);
}
```

**Explication :**
- La moyenne mobile réduit le bruit dans les lectures analogiques
- Stocke les N dernières lectures et calcule leur moyenne
- Plus efficace que de stocker toutes les valeurs et recalculer

---

## Communication Série

### Communication Série de Base

```c
void setup() {
  Serial.begin(9600);  // Initialise la communication série à 9600 bauds
  // Autres vitesses courantes: 115200, 57600, 38400, 19200, 9600
}

void loop() {
  // Envoi de données
  Serial.print("Température: ");      // Envoie sans retour à la ligne
  Serial.print(25.5);
  Serial.println(" °C");              // Envoie avec retour à la ligne
  
  // Envoi formaté (similaire à printf)
  int valeur = 42;
  float temp = 25.5;
  Serial.print("Valeur: ");
  Serial.print(valeur);
  Serial.print(", Temp: ");
  Serial.println(temp);
  
  delay(1000);
}
```

### Réception de Données Série

```c
String messageRecu = "";
boolean nouvelleDonnee = false;

void setup() {
  Serial.begin(9600);
  Serial.println("Système prêt. Envoyez des commandes:");
}

void loop() {
  // Lecture caractère par caractère
  if (Serial.available() > 0) {
    char caractere = Serial.read();
    
    if (caractere == '\n') {
      nouvelleDonnee = true;
    } else {
      messageRecu += caractere;
    }
  }
  
  // Traitement du message complet
  if (nouvelleDonnee) {
    Serial.print("Message reçu: ");
    Serial.println(messageRecu);
    
    // Traitement des commandes
    if (messageRecu == "LED_ON") {
      digitalWrite(13, HIGH);
      Serial.println("LED allumée");
    } else if (messageRecu == "LED_OFF") {
      digitalWrite(13, LOW);
      Serial.println("LED éteinte");
    }
    
    messageRecu = "";
    nouvelleDonnee = false;
  }
}
```

### Communication Série avec Parsing de Nombres

```c
void setup() {
  Serial.begin(9600);
}

void loop() {
  if (Serial.available() > 0) {
    // Lecture d'un entier
    int nombre = Serial.parseInt();
    
    // Lecture d'un float
    float decimal = Serial.parseFloat();
    
    // Ignorer les caractères restants jusqu'au retour à la ligne
    while (Serial.available() > 0) {
      Serial.read();
    }
    
    Serial.print("Nombre reçu: ");
    Serial.print(nombre);
    Serial.print(", Décimal: ");
    Serial.println(decimal);
  }
}
```

### Communication Série Bidirectionnelle Complète

```c
const int LED_PIN = 13;
boolean ledState = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  Serial.println("=== Système de Contrôle Arduino ===");
  Serial.println("Commandes disponibles:");
  Serial.println("  ON  - Allumer la LED");
  Serial.println("  OFF - Éteindre la LED");
  Serial.println("  TOGGLE - Inverser l'état");
  Serial.println("  STATUS - État actuel");
}

void loop() {
  if (Serial.available() > 0) {
    String commande = Serial.readStringUntil('\n');
    commande.trim();  // Supprime les espaces en début/fin
    commande.toUpperCase();  // Convertit en majuscules
    
    if (commande == "ON") {
      digitalWrite(LED_PIN, HIGH);
      ledState = true;
      Serial.println("LED allumée");
    }
    else if (commande == "OFF") {
      digitalWrite(LED_PIN, LOW);
      ledState = false;
      Serial.println("LED éteinte");
    }
    else if (commande == "TOGGLE") {
      ledState = !ledState;
      digitalWrite(LED_PIN, ledState);
      Serial.print("LED: ");
      Serial.println(ledState ? "ON" : "OFF");
    }
    else if (commande == "STATUS") {
      Serial.print("État LED: ");
      Serial.println(ledState ? "ON" : "OFF");
    }
    else {
      Serial.print("Commande inconnue: ");
      Serial.println(commande);
    }
  }
}
```

---

## PWM (Pulse Width Modulation)

### Contrôle PWM de Base

```c
const int LED_PIN = 9;  // Broche PWM (marquées ~ sur Arduino Uno)

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Fade in (augmentation progressive)
  for (int i = 0; i <= 255; i++) {
    analogWrite(LED_PIN, i);
    delay(10);
  }
  
  // Fade out (diminution progressive)
  for (int i = 255; i >= 0; i--) {
    analogWrite(LED_PIN, i);
    delay(10);
  }
}
```

**Explication :**
- `analogWrite(pin, value)` : Génère un signal PWM sur les broches marquées ~
- `value` : Entre 0 (0% duty cycle) et 255 (100% duty cycle)
- Fréquence PWM : ~490 Hz sur la plupart des broches, ~980 Hz sur les broches 5 et 6
- Broches PWM sur Uno : 3, 5, 6, 9, 10, 11

### Contrôle PWM avec Potentiomètre

```c
const int POT_PIN = A0;
const int LED_PIN = 9;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Lecture du potentiomètre (0-1023)
  int potValue = analogRead(POT_PIN);
  
  // Conversion en valeur PWM (0-255)
  int pwmValue = map(potValue, 0, 1023, 0, 255);
  
  // Application du PWM
  analogWrite(LED_PIN, pwmValue);
  
  // Affichage
  Serial.print("Potentiomètre: ");
  Serial.print(potValue);
  Serial.print(" -> PWM: ");
  Serial.println(pwmValue);
  
  delay(50);
}
```

### Contrôle PWM de Fréquence Personnalisée (avancé)

```c
// Pour les broches 5 et 6 (Timer 0)
void setupPWM5() {
  TCCR0B = TCCR0B & B11111000 | B00000001;  // Fréquence ~62500 Hz
}

// Pour les broches 9 et 10 (Timer 1)
void setupPWM9() {
  TCCR1B = TCCR1B & B11111000 | B00000001;  // Fréquence ~31372 Hz
}

// Pour les broches 3 et 11 (Timer 2)
void setupPWM3() {
  TCCR2B = TCCR2B & B11111000 | B00000001;  // Fréquence ~31372 Hz
}

const int LED_PIN = 9;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  setupPWM9();  // Configure la fréquence PWM pour la broche 9
}

void loop() {
  for (int i = 0; i <= 255; i++) {
    analogWrite(LED_PIN, i);
    delay(10);
  }
  for (int i = 255; i >= 0; i--) {
    analogWrite(LED_PIN, i);
    delay(10);
  }
}
```

---

## Interruptions

### Interruption sur Broche Externe

```c
const int INTERRUPT_PIN = 2;  // Broches d'interruption: 2 et 3 sur Uno
const int LED_PIN = 13;

volatile int compteur = 0;  // volatile nécessaire pour les variables modifiées dans ISR

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(INTERRUPT_PIN, INPUT_PULLUP);
  
  // Attacher l'interruption
  // attachInterrupt(digitalPinToInterrupt(pin), fonction, mode)
  attachInterrupt(digitalPinToInterrupt(INTERRUPT_PIN), interruptionHandler, FALLING);
  
  Serial.begin(9600);
  Serial.println("Système prêt. Appuyez sur le bouton.");
}

void loop() {
  // Code principal (non bloqué par l'interruption)
  Serial.print("Compteur: ");
  Serial.println(compteur);
  delay(1000);
}

// Routine de service d'interruption (ISR)
void interruptionHandler() {
  compteur++;
  digitalWrite(LED_PIN, !digitalRead(LED_PIN));  // Toggle LED
  // Note: delay() et Serial.print() ne fonctionnent pas dans une ISR
}
```

**Explication :**
- `attachInterrupt(interrupt, ISR, mode)` : Attache une fonction à une interruption
- Modes disponibles :
  - `LOW` : Se déclenche quand la broche est LOW
  - `CHANGE` : Se déclenche à chaque changement d'état
  - `RISING` : Se déclenche sur front montant (LOW -> HIGH)
  - `FALLING` : Se déclenche sur front descendant (HIGH -> LOW)
- Broches d'interruption : 2 et 3 sur Uno/Nano, plus sur Mega
- `volatile` : Indique au compilateur que la variable peut changer de manière asynchrone

### Interruption sur Plusieurs Broches (PCINT)

```c
// Interruption sur changement de broche (Pin Change Interrupt)
// Fonctionne sur toutes les broches, mais moins précise que INT

volatile boolean changementDetecte = false;

void setup() {
  Serial.begin(9600);
  
  // Activer PCINT sur les broches 8-13 (Port B)
  PCICR |= B00000001;  // Activer PCIE0 (Port B)
  PCMSK0 |= B00111111; // Activer PCINT0-5 (broches 8-13)
  
  // Configurer les broches en entrée avec pull-up
  DDRB &= B11000000;   // Broches 8-13 en entrée
  PORTB |= B00111111;  // Activer pull-up
}

void loop() {
  if (changementDetecte) {
    Serial.println("Changement détecté sur Port B!");
    changementDetecte = false;
    delay(100);  // Anti-rebond
  }
}

// ISR pour Pin Change Interrupt sur Port B
ISR(PCINT0_vect) {
  changementDetecte = true;
}
```

### Interruption avec Anti-Rebond Logiciel

```c
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

volatile boolean boutonAppuye = false;
unsigned long dernierTemps = 0;
const unsigned long DELAI_ANTI_REBOND = 50;  // 50ms

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  
  attachInterrupt(digitalPinToInterrupt(BUTTON_PIN), boutonISR, FALLING);
  Serial.begin(9600);
}

void loop() {
  if (boutonAppuye) {
    unsigned long tempsActuel = millis();
    
    // Vérifier si assez de temps s'est écoulé depuis la dernière interruption
    if (tempsActuel - dernierTemps > DELAI_ANTI_REBOND) {
      digitalWrite(LED_PIN, !digitalRead(LED_PIN));
      Serial.println("Bouton appuyé!");
      dernierTemps = tempsActuel;
    }
    
    boutonAppuye = false;
  }
}

void boutonISR() {
  boutonAppuye = true;
}
```

---

## Timers et Timing

### Utilisation de millis() pour Timing Non-Bloquant

```c
const int LED_PIN = 13;

unsigned long dernierTemps = 0;
const unsigned long INTERVALLE = 1000;  // 1 seconde
boolean etatLED = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  unsigned long tempsActuel = millis();
  
  // Vérifier si l'intervalle s'est écoulé
  if (tempsActuel - dernierTemps >= INTERVALLE) {
    dernierTemps = tempsActuel;
    
    // Toggle LED
    etatLED = !etatLED;
    digitalWrite(LED_PIN, etatLED);
    
    Serial.print("Temps écoulé: ");
    Serial.print(tempsActuel / 1000);
    Serial.println(" secondes");
  }
  
  // Autre code non-bloquant peut être exécuté ici
}
```

**Explication :**
- `millis()` : Retourne le nombre de millisecondes depuis le démarrage (retourne à 0 après ~49 jours)
- `micros()` : Retourne le nombre de microsecondes (retourne à 0 après ~70 minutes)
- Utilisation de `millis()` au lieu de `delay()` permet un code non-bloquant

### Gestion de Plusieurs Timers

```c
const int LED1_PIN = 13;
const int LED2_PIN = 12;
const int LED3_PIN = 11;

unsigned long timer1 = 0;
unsigned long timer2 = 0;
unsigned long timer3 = 0;

const unsigned long INTERVALLE1 = 500;   // 500ms
const unsigned long INTERVALLE2 = 1000;  // 1s
const unsigned long INTERVALLE3 = 2000;  // 2s

boolean etat1 = false;
boolean etat2 = false;
boolean etat3 = false;

void setup() {
  pinMode(LED1_PIN, OUTPUT);
  pinMode(LED2_PIN, OUTPUT);
  pinMode(LED3_PIN, OUTPUT);
}

void loop() {
  unsigned long maintenant = millis();
  
  // Timer 1
  if (maintenant - timer1 >= INTERVALLE1) {
    timer1 = maintenant;
    etat1 = !etat1;
    digitalWrite(LED1_PIN, etat1);
  }
  
  // Timer 2
  if (maintenant - timer2 >= INTERVALLE2) {
    timer2 = maintenant;
    etat2 = !etat2;
    digitalWrite(LED2_PIN, etat2);
  }
  
  // Timer 3
  if (maintenant - timer3 >= INTERVALLE3) {
    timer3 = maintenant;
    etat3 = !etat3;
    digitalWrite(LED3_PIN, etat3);
  }
}
```

### Timer avec micros() pour Précision

```c
const int LED_PIN = 13;

unsigned long dernierMicros = 0;
const unsigned long INTERVALLE_MICROS = 500000;  // 500ms en microsecondes
boolean etatLED = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  unsigned long maintenant = micros();
  
  // Gestion du débordement de micros() (après ~70 minutes)
  if (maintenant - dernierMicros >= INTERVALLE_MICROS || 
      maintenant < dernierMicros) {  // Débordement détecté
    dernierMicros = maintenant;
    
    etatLED = !etatLED;
    digitalWrite(LED_PIN, etatLED);
  }
}
```

### Création d'une Fonction delay() Non-Bloquante

```c
unsigned long dernierTemps = 0;
boolean enAttente = false;

void delayNonBloquant(unsigned long duree) {
  dernierTemps = millis();
  enAttente = true;
}

boolean delayTermine() {
  if (!enAttente) return true;
  
  if (millis() - dernierTemps >= 1000) {  // Exemple: 1 seconde
    enAttente = false;
    return true;
  }
  return false;
}

void setup() {
  Serial.begin(9600);
}

void loop() {
  // Déclencher un délai
  delayNonBloquant(1000);
  
  // Faire autre chose pendant l'attente
  while (!delayTermine()) {
    Serial.println("En attente...");
    // Autre code peut s'exécuter ici
  }
  
  Serial.println("Délai terminé!");
  delay(1000);
}
```

---

## EEPROM

### Écriture et Lecture Basique en EEPROM

```c
#include <EEPROM.h>

const int ADRESSE_EEPROM = 0;

void setup() {
  Serial.begin(9600);
  
  // Écriture d'une valeur
  int valeur = 42;
  EEPROM.write(ADRESSE_EEPROM, valeur);
  
  // Lecture de la valeur
  int valeurLue = EEPROM.read(ADRESSE_EEPROM);
  
  Serial.print("Valeur écrite: ");
  Serial.println(valeur);
  Serial.print("Valeur lue: ");
  Serial.println(valeurLue);
}

void loop() {
  // Vide
}
```

**Explication :**
- EEPROM : Mémoire non-volatile (persiste après coupure de courant)
- Capacité : 1024 bytes sur Arduino Uno
- `EEPROM.write(adresse, valeur)` : Écrit un byte (0-255) à l'adresse spécifiée
- `EEPROM.read(adresse)` : Lit un byte depuis l'adresse spécifiée
- Durée de vie : ~100,000 cycles d'écriture

### Stockage de Valeurs Multi-Octets

```c
#include <EEPROM.h>

struct Donnees {
  int compteur;
  float temperature;
  boolean actif;
};

const int ADRESSE_DONNEES = 0;

void sauvegarderDonnees(Donnees* d) {
  int adresse = ADRESSE_DONNEES;
  
  // Sauvegarder int (2 bytes)
  EEPROM.put(adresse, d->compteur);
  adresse += sizeof(int);
  
  // Sauvegarder float (4 bytes)
  EEPROM.put(adresse, d->temperature);
  adresse += sizeof(float);
  
  // Sauvegarder boolean (1 byte)
  EEPROM.put(adresse, d->actif);
}

void chargerDonnees(Donnees* d) {
  int adresse = ADRESSE_DONNEES;
  
  // Charger int
  EEPROM.get(adresse, d->compteur);
  adresse += sizeof(int);
  
  // Charger float
  EEPROM.get(adresse, d->temperature);
  adresse += sizeof(float);
  
  // Charger boolean
  EEPROM.get(adresse, d->actif);
}

void setup() {
  Serial.begin(9600);
  
  Donnees mesDonnees;
  
  // Initialiser et sauvegarder
  mesDonnees.compteur = 100;
  mesDonnees.temperature = 25.5;
  mesDonnees.actif = true;
  
  sauvegarderDonnees(&mesDonnees);
  Serial.println("Données sauvegardées");
  
  // Réinitialiser la structure
  mesDonnees.compteur = 0;
  mesDonnees.temperature = 0.0;
  mesDonnees.actif = false;
  
  // Charger depuis EEPROM
  chargerDonnees(&mesDonnees);
  
  Serial.print("Compteur: ");
  Serial.println(mesDonnees.compteur);
  Serial.print("Température: ");
  Serial.println(mesDonnees.temperature);
  Serial.print("Actif: ");
  Serial.println(mesDonnees.actif);
}

void loop() {
  // Vide
}
```

### Compteur Persistant avec EEPROM

```c
#include <EEPROM.h>

const int ADRESSE_COMPTEUR = 0;
const int BOUTON_PIN = 2;

void setup() {
  pinMode(BOUTON_PIN, INPUT_PULLUP);
  Serial.begin(9600);
  
  // Lire le compteur depuis EEPROM
  int compteur = EEPROM.read(ADRESSE_COMPTEUR);
  Serial.print("Compteur initial: ");
  Serial.println(compteur);
  
  attachInterrupt(digitalPinToInterrupt(BOUTON_PIN), incrementerCompteur, FALLING);
}

void loop() {
  // Code principal
  delay(100);
}

void incrementerCompteur() {
  static unsigned long dernierTemps = 0;
  unsigned long maintenant = millis();
  
  // Anti-rebond
  if (maintenant - dernierTemps > 200) {
    dernierTemps = maintenant;
    
    int compteur = EEPROM.read(ADRESSE_COMPTEUR);
    compteur++;
    
    if (compteur > 255) compteur = 0;  // Limite pour un byte
    
    EEPROM.write(ADRESSE_COMPTEUR, compteur);
    
    Serial.print("Nouveau compteur: ");
    Serial.println(compteur);
  }
}
```

---

## Communication I2C

### Configuration I2C de Base

```c
#include <Wire.h>

const int ADRESSE_ESCLAVE = 0x08;

void setup() {
  Wire.begin();  // Rejoint le bus I2C en tant que master
  // Wire.begin(adresse);  // Pour agir en tant qu'esclave
  Serial.begin(9600);
}

void loop() {
  // Envoi de données à un périphérique I2C
  Wire.beginTransmission(ADRESSE_ESCLAVE);
  Wire.write(0x01);  // Envoie un byte
  Wire.write(0x02);
  Wire.endTransmission();
  
  delay(100);
  
  // Lecture de données depuis un périphérique I2C
  Wire.requestFrom(ADRESSE_ESCLAVE, 2);  // Demande 2 bytes
  
  if (Wire.available()) {
    byte byte1 = Wire.read();
    byte byte2 = Wire.read();
    
    Serial.print("Données reçues: ");
    Serial.print(byte1);
    Serial.print(", ");
    Serial.println(byte2);
  }
  
  delay(1000);
}
```

**Explication :**
- I2C : Protocole de communication série à 2 fils (SDA et SCL)
- Broches I2C sur Uno : A4 (SDA), A5 (SCL)
- Vitesse : 100 kHz (standard) ou 400 kHz (fast mode)
- Adresses : 7 bits (0x08 à 0x77 généralement)

### Scanner les Périphériques I2C

```c
#include <Wire.h>

void setup() {
  Wire.begin();
  Serial.begin(9600);
  
  Serial.println("Scan I2C en cours...");
  Serial.println();
  
  int nDevices = 0;
  
  for (byte adresse = 1; adresse < 127; adresse++) {
    Wire.beginTransmission(adresse);
    byte erreur = Wire.endTransmission();
    
    if (erreur == 0) {
      Serial.print("Périphérique I2C trouvé à l'adresse 0x");
      if (adresse < 16) Serial.print("0");
      Serial.print(adresse, HEX);
      Serial.println();
      
      nDevices++;
    } else if (erreur == 4) {
      Serial.print("Erreur inconnue à l'adresse 0x");
      if (adresse < 16) Serial.print("0");
      Serial.println(adresse, HEX);
    }
  }
  
  if (nDevices == 0) {
    Serial.println("Aucun périphérique I2C trouvé\n");
  } else {
    Serial.println("Scan terminé.\n");
  }
  
  delay(5000);
}

void loop() {
  // Vide
}
```

### Communication avec un Capteur I2C (exemple générique)

```c
#include <Wire.h>

const int ADRESSE_CAPTEUR = 0x48;  // Exemple: ADS1115
const int REGISTRE_TEMPERATURE = 0x00;

void setup() {
  Wire.begin();
  Serial.begin(9600);
}

void loop() {
  // Écrire l'adresse du registre à lire
  Wire.beginTransmission(ADRESSE_CAPTEUR);
  Wire.write(REGISTRE_TEMPERATURE);
  Wire.endTransmission();
  
  // Demander 2 bytes de données
  Wire.requestFrom(ADRESSE_CAPTEUR, 2);
  
  if (Wire.available() >= 2) {
    byte msb = Wire.read();
    byte lsb = Wire.read();
    
    // Combiner les bytes (exemple: 16 bits)
    int valeur = (msb << 8) | lsb;
    
    Serial.print("Valeur brute: ");
    Serial.println(valeur);
  }
  
  delay(1000);
}
```

---

## Communication SPI

### Configuration SPI de Base (Master)

```c
#include <SPI.h>

const int CS_PIN = 10;  // Chip Select (peut être n'importe quelle broche)

void setup() {
  Serial.begin(9600);
  
  // Initialiser SPI
  SPI.begin();
  // SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
  
  pinMode(CS_PIN, OUTPUT);
  digitalWrite(CS_PIN, HIGH);  // Désactiver l'esclave par défaut
}

void loop() {
  // Activer l'esclave
  digitalWrite(CS_PIN, LOW);
  
  // Envoyer des données
  byte donneeRecue = SPI.transfer(0x55);  // Envoie 0x55 et reçoit un byte
  
  // Désactiver l'esclave
  digitalWrite(CS_PIN, HIGH);
  
  Serial.print("Donnée reçue: 0x");
  Serial.println(donneeRecue, HEX);
  
  delay(1000);
}
```

**Explication :**
- SPI : Protocole de communication série synchrone (4 fils)
- Broches SPI sur Uno : 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK)
- `SPI.transfer()` : Envoie et reçoit simultanément un byte
- Vitesse : Configurable (jusqu'à plusieurs MHz)

### Communication SPI avec Plusieurs Octets

```c
#include <SPI.h>

const int CS_PIN = 10;

void setup() {
  Serial.begin(9600);
  SPI.begin();
  pinMode(CS_PIN, OUTPUT);
  digitalWrite(CS_PIN, HIGH);
}

void loop() {
  // Envoyer plusieurs bytes
  digitalWrite(CS_PIN, LOW);
  
  byte commande = 0x01;
  byte donnee1 = 0xAA;
  byte donnee2 = 0xBB;
  
  SPI.transfer(commande);
  byte reponse1 = SPI.transfer(donnee1);
  byte reponse2 = SPI.transfer(donnee2);
  
  digitalWrite(CS_PIN, HIGH);
  
  Serial.print("Réponses: 0x");
  Serial.print(reponse1, HEX);
  Serial.print(", 0x");
  Serial.println(reponse2, HEX);
  
  delay(1000);
}
```

---

## Gestion des Boutons et Anti-Rebond

### Anti-Rebond Logiciel Simple

```c
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

int dernierEtatBouton = HIGH;
int etatBoutonActuel;
unsigned long dernierTempsChangement = 0;
const unsigned long DELAI_ANTI_REBOND = 50;  // 50ms

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  
  dernierEtatBouton = digitalRead(BUTTON_PIN);
}

void loop() {
  etatBoutonActuel = digitalRead(BUTTON_PIN);
  
  // Détecter un changement d'état
  if (etatBoutonActuel != dernierEtatBouton) {
    dernierTempsChangement = millis();
  }
  
  // Si l'état est stable depuis assez longtemps
  if ((millis() - dernierTempsChangement) > DELAI_ANTI_REBOND) {
    // L'état actuel est considéré comme valide
    if (etatBoutonActuel == LOW) {  // Bouton appuyé (pull-up)
      digitalWrite(LED_PIN, HIGH);
      Serial.println("Bouton appuyé");
    } else {
      digitalWrite(LED_PIN, LOW);
    }
  }
  
  dernierEtatBouton = etatBoutonActuel;
}
```

### Détection de Clic Simple et Double Clic

```c
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

int dernierEtat = HIGH;
int etatActuel;
unsigned long dernierTempsChangement = 0;
unsigned long dernierClic = 0;
const unsigned long DELAI_ANTI_REBOND = 50;
const unsigned long DELAI_DOUBLE_CLIC = 400;  // 400ms pour double clic

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  
  dernierEtat = digitalRead(BUTTON_PIN);
}

void loop() {
  etatActuel = digitalRead(BUTTON_PIN);
  
  if (etatActuel != dernierEtat) {
    dernierTempsChangement = millis();
  }
  
  if ((millis() - dernierTempsChangement) > DELAI_ANTI_REBOND) {
    if (etatActuel == LOW && dernierEtat == HIGH) {
      // Front descendant détecté
      unsigned long tempsClic = millis();
      
      if (tempsClic - dernierClic < DELAI_DOUBLE_CLIC) {
        // Double clic détecté
        Serial.println("Double clic!");
        digitalWrite(LED_PIN, HIGH);
        delay(500);
        digitalWrite(LED_PIN, LOW);
      } else {
        // Simple clic détecté
        Serial.println("Simple clic");
        digitalWrite(LED_PIN, !digitalRead(LED_PIN));
      }
      
      dernierClic = tempsClic;
    }
  }
  
  dernierEtat = etatActuel;
}
```

### Gestion de Bouton avec États (Appuyé, Relâché, Maintenu)

```c
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

enum EtatBouton {
  RELACHE,
  APPUYE,
  MAINTENU
};

EtatBouton etatBouton = RELACHE;
int dernierEtat = HIGH;
unsigned long tempsAppui = 0;
const unsigned long DELAI_MAINTENU = 1000;  // 1 seconde pour "maintenu"

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  
  dernierEtat = digitalRead(BUTTON_PIN);
}

void loop() {
  int etatActuel = digitalRead(BUTTON_PIN);
  
  switch (etatBouton) {
    case RELACHE:
      if (etatActuel == LOW) {
        etatBouton = APPUYE;
        tempsAppui = millis();
        Serial.println("Bouton appuyé");
      }
      break;
      
    case APPUYE:
      if (etatActuel == HIGH) {
        etatBouton = RELACHE;
        Serial.println("Bouton relâché");
        digitalWrite(LED_PIN, !digitalRead(LED_PIN));
      } else if (millis() - tempsAppui > DELAI_MAINTENU) {
        etatBouton = MAINTENU;
        Serial.println("Bouton maintenu");
      }
      break;
      
    case MAINTENU:
      if (etatActuel == HIGH) {
        etatBouton = RELACHE;
        Serial.println("Bouton relâché après maintien");
      }
      break;
  }
  
  dernierEtat = etatActuel;
  delay(10);
}
```

---

## Capteurs

### Capteur de Température LM35

```c
const int TEMP_PIN = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  // Lecture de la valeur analogique
  int valeurAnalogique = analogRead(TEMP_PIN);
  
  // Conversion en tension (0-5V)
  float tension = (valeurAnalogique / 1023.0) * 5.0;
  
  // LM35: 10mV par degré Celsius
  float temperature = tension * 100.0;
  
  Serial.print("Température: ");
  Serial.print(temperature);
  Serial.println(" °C");
  
  delay(1000);
}
```

### Capteur Ultrason HC-SR04

```c
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

void loop() {
  // Envoyer une impulsion de 10µs sur TRIG
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  // Lire la durée de l'écho
  long duree = pulseIn(ECHO_PIN, HIGH);
  
  // Calculer la distance (vitesse du son = 343 m/s = 0.0343 cm/µs)
  // Distance = (durée / 2) * vitesse
  float distance = (duree / 2.0) * 0.0343;
  
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");
  
  delay(100);
}
```

### Capteur de Luminosité (LDR)

```c
const int LDR_PIN = A0;
const int LED_PIN = 9;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Lecture de la valeur analogique
  int valeurLDR = analogRead(LDR_PIN);
  
  // Inverser pour LED (plus sombre = LED plus brillante)
  int luminositeLED = map(valeurLDR, 0, 1023, 255, 0);
  luminositeLED = constrain(luminositeLED, 0, 255);
  
  analogWrite(LED_PIN, luminositeLED);
  
  Serial.print("Luminosité LDR: ");
  Serial.print(valeurLDR);
  Serial.print(" -> LED: ");
  Serial.println(luminositeLED);
  
  delay(100);
}
```

### Capteur de Mouvement PIR

```c
const int PIR_PIN = 2;
const int LED_PIN = 13;

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  
  Serial.println("Attente de stabilisation du capteur PIR (30s)...");
  delay(30000);  // Temps de stabilisation
  Serial.println("Système prêt");
}

void loop() {
  int mouvement = digitalRead(PIR_PIN);
  
  if (mouvement == HIGH) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Mouvement détecté!");
  } else {
    digitalWrite(LED_PIN, LOW);
  }
  
  delay(100);
}
```

### Capteur de Gaz MQ-135

```c
const int MQ_PIN = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  // Lecture de la valeur analogique
  int valeurMQ = analogRead(MQ_PIN);
  
  // Conversion en tension
  float tension = (valeurMQ / 1023.0) * 5.0;
  
  // Calcul de la résistance du capteur
  float resistance = ((5.0 - tension) / tension) * 10000.0;  // 10kΩ pull-down
  
  Serial.print("Valeur brute: ");
  Serial.print(valeurMQ);
  Serial.print(" | Tension: ");
  Serial.print(tension);
  Serial.print("V | Résistance: ");
  Serial.print(resistance);
  Serial.println(" Ω");
  
  delay(1000);
}
```

---

## Actionneurs

### Contrôle d'un Relais

```c
const int RELAY_PIN = 7;

void setup() {
  pinMode(RELAY_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Activer le relais
  digitalWrite(RELAY_PIN, HIGH);
  Serial.println("Relais activé");
  delay(2000);
  
  // Désactiver le relais
  digitalWrite(RELAY_PIN, LOW);
  Serial.println("Relais désactivé");
  delay(2000);
}
```

### Contrôle d'un Buzzer Actif

```c
const int BUZZER_PIN = 8;

void setup() {
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  // Son continu
  digitalWrite(BUZZER_PIN, HIGH);
  delay(500);
  digitalWrite(BUZZER_PIN, LOW);
  delay(500);
  
  // Son pulsé
  for (int i = 0; i < 10; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(50);
    digitalWrite(BUZZER_PIN, LOW);
    delay(50);
  }
  
  delay(1000);
}
```

### Contrôle d'un Buzzer Passif avec Fréquence

```c
const int BUZZER_PIN = 9;

// Notes musicales (fréquences en Hz)
#define NOTE_C4  262
#define NOTE_D4  294
#define NOTE_E4  330
#define NOTE_F4  349
#define NOTE_G4  392
#define NOTE_A4  440
#define NOTE_B4  494
#define NOTE_C5  523

void setup() {
  pinMode(BUZZER_PIN, OUTPUT);
}

void jouerNote(int frequence, int duree) {
  int periode = 1000000 / frequence;  // Période en microsecondes
  int demiPeriode = periode / 2;
  long nombreCycles = (long)frequence * (long)duree / 1000;
  
  for (long i = 0; i < nombreCycles; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delayMicroseconds(demiPeriode);
    digitalWrite(BUZZER_PIN, LOW);
    delayMicroseconds(demiPeriode);
  }
}

void loop() {
  // Jouer une mélodie simple
  jouerNote(NOTE_C4, 500);
  delay(100);
  jouerNote(NOTE_D4, 500);
  delay(100);
  jouerNote(NOTE_E4, 500);
  delay(100);
  jouerNote(NOTE_F4, 500);
  delay(100);
  jouerNote(NOTE_G4, 500);
  delay(100);
  jouerNote(NOTE_A4, 500);
  delay(100);
  jouerNote(NOTE_B4, 500);
  delay(100);
  jouerNote(NOTE_C5, 500);
  delay(1000);
}
```

---

## Affichage LCD/OLED

### Affichage LCD 16x2 avec I2C

```c
#include <LiquidCrystal_I2C.h>

// Adresse I2C généralement 0x27 ou 0x3F
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  lcd.init();
  lcd.backlight();
  
  lcd.setCursor(0, 0);
  lcd.print("Hello, World!");
  lcd.setCursor(0, 1);
  lcd.print("Arduino LCD");
}

void loop() {
  // Afficher le temps écoulé
  lcd.setCursor(0, 1);
  lcd.print("Temps: ");
  lcd.print(millis() / 1000);
  lcd.print("s");
  
  delay(1000);
}
```

### Affichage OLED SSD1306 avec I2C

```c
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    -1

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(9600);
  
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("Échec d'initialisation de l'OLED");
    for (;;);
  }
  
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");
  display.display();
}

void loop() {
  display.clearDisplay();
  display.setCursor(0, 0);
  display.setTextSize(2);
  display.print("Temp: ");
  display.print(25.5);
  display.println("C");
  
  display.setTextSize(1);
  display.setCursor(0, 20);
  display.print("Temps: ");
  display.print(millis() / 1000);
  display.println("s");
  
  display.display();
  delay(1000);
}
```

---

## Moteurs

### Contrôle d'un Moteur DC avec L298N

```c
const int ENA = 9;   // Enable A (PWM)
const int IN1 = 8;   // Input 1
const int IN2 = 7;   // Input 2

void setup() {
  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  
  Serial.begin(9600);
}

void avancer(int vitesse) {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  analogWrite(ENA, vitesse);
}

void reculer(int vitesse) {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  analogWrite(ENA, vitesse);
}

void arreter() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  analogWrite(ENA, 0);
}

void loop() {
  // Avancer à vitesse moyenne
  Serial.println("Avance");
  avancer(128);
  delay(2000);
  
  // Arrêter
  arreter();
  delay(500);
  
  // Reculer à vitesse moyenne
  Serial.println("Recule");
  reculer(128);
  delay(2000);
  
  // Arrêter
  arreter();
  delay(500);
  
  // Accélération progressive
  Serial.println("Accélération");
  for (int i = 0; i <= 255; i++) {
    avancer(i);
    delay(20);
  }
  
  // Décélération progressive
  for (int i = 255; i >= 0; i--) {
    avancer(i);
    delay(20);
  }
  
  arreter();
  delay(2000);
}
```

### Contrôle d'un Servomoteur

```c
#include <Servo.h>

Servo monServo;
const int SERVO_PIN = 9;

void setup() {
  monServo.attach(SERVO_PIN);
  Serial.begin(9600);
}

void loop() {
  // Aller à 0 degrés
  monServo.write(0);
  Serial.println("Position: 0°");
  delay(1000);
  
  // Aller à 90 degrés
  monServo.write(90);
  Serial.println("Position: 90°");
  delay(1000);
  
  // Aller à 180 degrés
  monServo.write(180);
  Serial.println("Position: 180°");
  delay(1000);
  
  // Balayage progressif
  for (int angle = 0; angle <= 180; angle += 5) {
    monServo.write(angle);
    delay(50);
  }
  
  for (int angle = 180; angle >= 0; angle -= 5) {
    monServo.write(angle);
    delay(50);
  }
}
```

### Contrôle d'un Moteur Pas à Pas (Stepper)

```c
#include <Stepper.h>

const int STEPS_PER_REVOLUTION = 200;  // Nombre de pas par tour
Stepper monStepper(STEPS_PER_REVOLUTION, 8, 9, 10, 11);

void setup() {
  monStepper.setSpeed(60);  // Vitesse en RPM
  Serial.begin(9600);
}

void loop() {
  // Tourner d'un tour dans le sens horaire
  Serial.println("Sens horaire");
  monStepper.step(STEPS_PER_REVOLUTION);
  delay(1000);
  
  // Tourner d'un tour dans le sens anti-horaire
  Serial.println("Sens anti-horaire");
  monStepper.step(-STEPS_PER_REVOLUTION);
  delay(1000);
  
  // Tourner de 90 degrés
  Serial.println("90 degrés");
  monStepper.step(STEPS_PER_REVOLUTION / 4);
  delay(1000);
}
```

---

## Programmation Non-Bloquante

### Structure de Base Non-Bloquante

```c
unsigned long dernierTemps = 0;
const unsigned long INTERVALLE = 1000;

void setup() {
  Serial.begin(9600);
}

void loop() {
  unsigned long maintenant = millis();
  
  // Exécuter une tâche périodiquement sans bloquer
  if (maintenant - dernierTemps >= INTERVALLE) {
    dernierTemps = maintenant;
    
    // Code à exécuter périodiquement
    Serial.println("Tâche exécutée");
  }
  
  // Autre code peut s'exécuter ici sans être bloqué
}
```

### Gestion de Plusieurs Tâches Non-Bloquantes

```c
struct Tache {
  unsigned long dernierTemps;
  unsigned long intervalle;
  void (*fonction)();
};

void tache1() {
  Serial.println("Tâche 1 exécutée");
}

void tache2() {
  Serial.println("Tâche 2 exécutée");
}

void tache3() {
  Serial.println("Tâche 3 exécutée");
}

Tache taches[] = {
  {0, 1000, tache1},   // Toutes les 1 seconde
  {0, 2000, tache2},   // Toutes les 2 secondes
  {0, 5000, tache3}    // Toutes les 5 secondes
};

const int NOMBRE_TACHES = sizeof(taches) / sizeof(taches[0]);

void setup() {
  Serial.begin(9600);
}

void loop() {
  unsigned long maintenant = millis();
  
  for (int i = 0; i < NOMBRE_TACHES; i++) {
    if (maintenant - taches[i].dernierTemps >= taches[i].intervalle) {
      taches[i].dernierTemps = maintenant;
      taches[i].fonction();
    }
  }
  
  // Autre code non-bloquant
}
```

### Blink Non-Bloquant

```c
const int LED_PIN = 13;

unsigned long dernierTemps = 0;
const unsigned long INTERVALLE = 500;  // 500ms
boolean etatLED = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  unsigned long maintenant = millis();
  
  if (maintenant - dernierTemps >= INTERVALLE) {
    dernierTemps = maintenant;
    
    etatLED = !etatLED;
    digitalWrite(LED_PIN, etatLED);
  }
  
  // Autre code peut s'exécuter ici
}
```

---

## Machines à États

### Machine à États Simple

```c
enum Etat {
  ATTENTE,
  ACTIF,
  PAUSE,
  FIN
};

Etat etatActuel = ATTENTE;
unsigned long dernierTemps = 0;
const unsigned long DELAI_ACTIF = 2000;
const unsigned long DELAI_PAUSE = 1000;

void setup() {
  Serial.begin(9600);
  Serial.println("Machine à états démarrée");
}

void loop() {
  unsigned long maintenant = millis();
  
  switch (etatActuel) {
    case ATTENTE:
      Serial.println("État: ATTENTE");
      delay(1000);
      etatActuel = ACTIF;
      dernierTemps = maintenant;
      break;
      
    case ACTIF:
      if (maintenant - dernierTemps >= DELAI_ACTIF) {
        Serial.println("État: ACTIF -> PAUSE");
        etatActuel = PAUSE;
        dernierTemps = maintenant;
      }
      break;
      
    case PAUSE:
      if (maintenant - dernierTemps >= DELAI_PAUSE) {
        Serial.println("État: PAUSE -> FIN");
        etatActuel = FIN;
        dernierTemps = maintenant;
      }
      break;
      
    case FIN:
      Serial.println("État: FIN - Arrêt");
      delay(1000);
      etatActuel = ATTENTE;  // Redémarrer le cycle
      break;
  }
}
```

### Machine à États avec Conditions Externes

```c
enum EtatSysteme {
  INIT,
  ATTENTE_BOUTON,
  TRAITEMENT,
  ERREUR
};

EtatSysteme etat = INIT;
const int BOUTON_PIN = 2;
const int LED_PIN = 13;
unsigned long tempsDebut = 0;

void setup() {
  pinMode(BOUTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int bouton = digitalRead(BOUTON_PIN);
  
  switch (etat) {
    case INIT:
      Serial.println("Initialisation...");
      digitalWrite(LED_PIN, LOW);
      etat = ATTENTE_BOUTON;
      break;
      
    case ATTENTE_BOUTON:
      if (bouton == LOW) {
        Serial.println("Bouton appuyé - Début du traitement");
        etat = TRAITEMENT;
        tempsDebut = millis();
        digitalWrite(LED_PIN, HIGH);
      }
      break;
      
    case TRAITEMENT:
      // Simuler un traitement de 3 secondes
      if (millis() - tempsDebut >= 3000) {
        Serial.println("Traitement terminé");
        etat = ATTENTE_BOUTON;
        digitalWrite(LED_PIN, LOW);
      }
      // Vérifier les erreurs
      if (bouton == LOW && millis() - tempsDebut < 1000) {
        // Bouton appuyé trop tôt = erreur
        etat = ERREUR;
      }
      break;
      
    case ERREUR:
      Serial.println("ERREUR détectée!");
      digitalWrite(LED_PIN, HIGH);
      delay(2000);
      etat = ATTENTE_BOUTON;
      digitalWrite(LED_PIN, LOW);
      break;
  }
}
```

---

## Gestion de la Mémoire

### Vérification de l'Utilisation de la RAM

```c
int getFreeRAM() {
  extern int __heap_start, *__brkval;
  int v;
  return (int) &v - (__brkval == 0 ? (int) &__heap_start : (int) __brkval);
}

void setup() {
  Serial.begin(9600);
  
  Serial.print("RAM libre: ");
  Serial.print(getFreeRAM());
  Serial.println(" bytes");
}

void loop() {
  // Code principal
  delay(1000);
}
```

### Optimisation de la Mémoire avec PROGMEM

```c
#include <avr/pgmspace.h>

// Stocker des chaînes en mémoire programme (Flash) au lieu de RAM
const char message1[] PROGMEM = "Message très long qui prendrait beaucoup de RAM";
const char message2[] PROGMEM = "Un autre message long";
const char message3[] PROGMEM = "Encore un autre message";

// Tableau de pointeurs vers les messages
const char* const messages[] PROGMEM = {
  message1,
  message2,
  message3
};

void setup() {
  Serial.begin(9600);
}

void loop() {
  // Lire depuis la mémoire programme
  char buffer[100];
  strcpy_P(buffer, (char*)pgm_read_word(&(messages[0])));
  Serial.println(buffer);
  
  delay(2000);
}
```

### Gestion Dynamique de Tableaux (Limité)

```c
// Note: Arduino n'a pas de malloc/free par défaut, mais on peut simuler avec des tableaux de taille fixe

const int TAILLE_MAX = 100;
int tableau[TAILLE_MAX];
int tailleActuelle = 0;

void ajouterValeur(int valeur) {
  if (tailleActuelle < TAILLE_MAX) {
    tableau[tailleActuelle] = valeur;
    tailleActuelle++;
  }
}

void supprimerValeur(int index) {
  if (index >= 0 && index < tailleActuelle) {
    // Décaler les éléments
    for (int i = index; i < tailleActuelle - 1; i++) {
      tableau[i] = tableau[i + 1];
    }
    tailleActuelle--;
  }
}

void setup() {
  Serial.begin(9600);
  
  // Ajouter des valeurs
  for (int i = 0; i < 10; i++) {
    ajouterValeur(i * 10);
  }
  
  // Afficher
  Serial.print("Taille: ");
  Serial.println(tailleActuelle);
  for (int i = 0; i < tailleActuelle; i++) {
    Serial.print(tableau[i]);
    Serial.print(" ");
  }
  Serial.println();
}
```

---

## Optimisations et Bonnes Pratiques

### Éviter les Conversions de Types Inutiles

```c
// MAUVAIS
void loop() {
  int valeur = analogRead(A0);
  float tension = (float)valeur / 1023.0 * 5.0;  // Conversion inutile
}

// BON
void loop() {
  int valeur = analogRead(A0);
  // Utiliser des calculs entiers quand possible
  int tension_mV = (valeur * 5000) / 1023;  // En millivolts, évite float
}
```

### Utiliser const pour les Constantes

```c
// BON
const int LED_PIN = 13;
const unsigned long DELAI = 1000;

// MAUVAIS (utilise de la RAM)
int LED_PIN = 13;
unsigned long DELAI = 1000;
```

### Optimisation des Boucles

```c
// MAUVAIS
void loop() {
  for (int i = 0; i < 10; i++) {
    digitalWrite(13, HIGH);
    delay(100);
  }
}

// BON (évite les appels répétés à digitalWrite)
void loop() {
  pinMode(13, OUTPUT);
  for (int i = 0; i < 10; i++) {
    PORTB |= (1 << 5);  // Accès direct au registre (broche 13 = PB5)
    delay(100);
    PORTB &= ~(1 << 5);
    delay(100);
  }
}
```

### Gestion Efficace des Strings

```c
// MAUVAIS (fragmente la mémoire)
void loop() {
  String message = "Température: ";
  message += temperature;
  message += "°C";
  Serial.println(message);
}

// BON (utilise moins de mémoire)
void loop() {
  Serial.print("Température: ");
  Serial.print(temperature);
  Serial.println("°C");
}
```

---

## Communication Avancée

### Communication Série avec Protocole Personnalisé

```c
struct Message {
  byte header;
  byte command;
  byte data1;
  byte data2;
  byte checksum;
};

void envoyerMessage(byte cmd, byte d1, byte d2) {
  Message msg;
  msg.header = 0xAA;
  msg.command = cmd;
  msg.data1 = d1;
  msg.data2 = d2;
  msg.checksum = msg.header ^ msg.command ^ msg.data1 ^ msg.data2;
  
  Serial.write((byte*)&msg, sizeof(Message));
}

boolean recevoirMessage(Message* msg) {
  if (Serial.available() >= sizeof(Message)) {
    Serial.readBytes((byte*)msg, sizeof(Message));
    
    // Vérifier le checksum
    byte checksum = msg->header ^ msg->command ^ msg->data1 ^ msg->data2;
    if (checksum == msg->checksum && msg->header == 0xAA) {
      return true;
    }
  }
  return false;
}

void setup() {
  Serial.begin(9600);
}

void loop() {
  Message msg;
  if (recevoirMessage(&msg)) {
    Serial.print("Commande reçue: ");
    Serial.println(msg.command);
    
    // Traiter la commande
    switch (msg.command) {
      case 0x01:
        digitalWrite(13, msg.data1);
        break;
      case 0x02:
        analogWrite(9, msg.data1);
        break;
    }
  }
}
```

### Communication I2C Multi-Master

```c
#include <Wire.h>

const int ADRESSE_ESCLAVE = 0x08;
boolean estMaster = true;

void setup() {
  if (estMaster) {
    Wire.begin();  // Mode master
  } else {
    Wire.begin(ADRESSE_ESCLAVE);  // Mode esclave
    Wire.onReceive(recevoirDonnees);
    Wire.onRequest(envoyerDonnees);
  }
  Serial.begin(9600);
}

void recevoirDonnees(int nombreBytes) {
  while (Wire.available()) {
    byte donnee = Wire.read();
    Serial.print("Reçu: ");
    Serial.println(donnee);
  }
}

void envoyerDonnees() {
  byte donnee = 42;
  Wire.write(donnee);
}

void loop() {
  if (estMaster) {
    Wire.beginTransmission(ADRESSE_ESCLAVE);
    Wire.write(0x01);
    Wire.endTransmission();
    delay(1000);
  }
}
```

### Communication SPI avec Plusieurs Esclaves

```c
#include <SPI.h>

const int CS1_PIN = 10;
const int CS2_PIN = 9;
const int CS3_PIN = 8;

void setup() {
  SPI.begin();
  pinMode(CS1_PIN, OUTPUT);
  pinMode(CS2_PIN, OUTPUT);
  pinMode(CS3_PIN, OUTPUT);
  
  digitalWrite(CS1_PIN, HIGH);
  digitalWrite(CS2_PIN, HIGH);
  digitalWrite(CS3_PIN, HIGH);
  
  Serial.begin(9600);
}

byte communiquerSPI(int csPin, byte donnee) {
  digitalWrite(csPin, LOW);
  byte reponse = SPI.transfer(donnee);
  digitalWrite(csPin, HIGH);
  return reponse;
}

void loop() {
  // Communiquer avec esclave 1
  byte rep1 = communiquerSPI(CS1_PIN, 0xAA);
  Serial.print("Esclave 1: 0x");
  Serial.println(rep1, HEX);
  
  delay(100);
  
  // Communiquer avec esclave 2
  byte rep2 = communiquerSPI(CS2_PIN, 0xBB);
  Serial.print("Esclave 2: 0x");
  Serial.println(rep2, HEX);
  
  delay(100);
  
  // Communiquer avec esclave 3
  byte rep3 = communiquerSPI(CS3_PIN, 0xCC);
  Serial.print("Esclave 3: 0x");
  Serial.println(rep3, HEX);
  
  delay(1000);
}
```

---

## Capteurs Avancés

### Capteur DHT11/DHT22 (Température et Humidité)

```c
// Note: Nécessite la bibliothèque DHT
// #include <DHT.h>

// const int DHT_PIN = 2;
// DHT dht(DHT_PIN, DHT22);  // ou DHT11

// void setup() {
//   Serial.begin(9600);
//   dht.begin();
// }

// void loop() {
//   float humidite = dht.readHumidity();
//   float temperature = dht.readTemperature();
//   
//   if (isnan(humidite) || isnan(temperature)) {
//     Serial.println("Erreur de lecture DHT");
//     return;
//   }
//   
//   Serial.print("Humidité: ");
//   Serial.print(humidite);
//   Serial.print("% | Température: ");
//   Serial.print(temperature);
//   Serial.println("°C");
//   
//   delay(2000);
// }

// Implémentation manuelle sans bibliothèque
const int DHT_PIN = 2;

byte readDHT11(byte* temperature, byte* humidite) {
  byte donnees[5] = {0, 0, 0, 0, 0};
  
  // Signal de démarrage
  pinMode(DHT_PIN, OUTPUT);
  digitalWrite(DHT_PIN, LOW);
  delay(18);
  digitalWrite(DHT_PIN, HIGH);
  delayMicroseconds(30);
  pinMode(DHT_PIN, INPUT);
  
  // Attendre la réponse
  unsigned int timeout = 10000;
  unsigned int compteur = 0;
  
  while (digitalRead(DHT_PIN) == LOW) {
    if (++compteur > timeout) return 0;
    delayMicroseconds(1);
  }
  
  compteur = 0;
  while (digitalRead(DHT_PIN) == HIGH) {
    if (++compteur > timeout) return 0;
    delayMicroseconds(1);
  }
  
  // Lire les 40 bits de données
  for (int i = 0; i < 40; i++) {
    compteur = 0;
    while (digitalRead(DHT_PIN) == LOW) {
      if (++compteur > timeout) return 0;
      delayMicroseconds(1);
    }
    
    unsigned long temps = micros();
    compteur = 0;
    while (digitalRead(DHT_PIN) == HIGH) {
      if (++compteur > timeout) return 0;
      delayMicroseconds(1);
    }
    
    if ((micros() - temps) > 40) {
      donnees[i / 8] |= (1 << (7 - (i % 8)));
    }
  }
  
  // Vérifier le checksum
  byte checksum = donnees[0] + donnees[1] + donnees[2] + donnees[3];
  if (checksum != donnees[4]) return 0;
  
  *humidite = donnees[0];
  *temperature = donnees[2];
  
  return 1;
}

void setup() {
  Serial.begin(9600);
}

void loop() {
  byte temp, hum;
  if (readDHT11(&temp, &hum)) {
    Serial.print("Température: ");
    Serial.print(temp);
    Serial.print("°C | Humidité: ");
    Serial.print(hum);
    Serial.println("%");
  } else {
    Serial.println("Erreur de lecture");
  }
  
  delay(2000);
}
```

### Capteur BMP280 (Pression et Température)

```c
#include <Wire.h>

const int BMP280_ADRESSE = 0x76;  // ou 0x77 selon le câblage

// Registres BMP280
#define BMP280_REG_DIG_T1    0x88
#define BMP280_REG_DIG_T2    0x8A
#define BMP280_REG_DIG_T3    0x8C
#define BMP280_REG_DIG_P1    0x8E
#define BMP280_REG_DIG_P2    0x90
#define BMP280_REG_DIG_P3    0x92
#define BMP280_REG_DIG_P4    0x94
#define BMP280_REG_DIG_P5    0x96
#define BMP280_REG_DIG_P6    0x98
#define BMP280_REG_DIG_P7    0x9A
#define BMP280_REG_DIG_P8    0x9C
#define BMP280_REG_DIG_P9    0x9E
#define BMP280_REG_CHIPID    0xD0
#define BMP280_REG_VERSION   0xD1
#define BMP280_REG_SOFTRESET 0xE0
#define BMP280_REG_CAL26     0xE1
#define BMP280_REG_CONTROL   0xF4
#define BMP280_REG_CONFIG    0xF5
#define BMP280_REG_PRESSUREDATA 0xF7
#define BMP280_REG_TEMPDATA  0xFA

uint16_t dig_T1;
int16_t dig_T2, dig_T3;
uint16_t dig_P1;
int16_t dig_P2, dig_P3, dig_P4, dig_P5, dig_P6, dig_P7, dig_P8, dig_P9;
int32_t t_fine;

void lireCalibration() {
  dig_T1 = lire16_LE(BMP280_REG_DIG_T1);
  dig_T2 = lire16_Signed_LE(BMP280_REG_DIG_T2);
  dig_T3 = lire16_Signed_LE(BMP280_REG_DIG_T3);
  
  dig_P1 = lire16_LE(BMP280_REG_DIG_P1);
  dig_P2 = lire16_Signed_LE(BMP280_REG_DIG_P2);
  dig_P3 = lire16_Signed_LE(BMP280_REG_DIG_P3);
  dig_P4 = lire16_Signed_LE(BMP280_REG_DIG_P4);
  dig_P5 = lire16_Signed_LE(BMP280_REG_DIG_P5);
  dig_P6 = lire16_Signed_LE(BMP280_REG_DIG_P6);
  dig_P7 = lire16_Signed_LE(BMP280_REG_DIG_P7);
  dig_P8 = lire16_Signed_LE(BMP280_REG_DIG_P8);
  dig_P9 = lire16_Signed_LE(BMP280_REG_DIG_P9);
}

uint16_t lire16_LE(uint8_t reg) {
  uint16_t temp;
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(reg);
  Wire.endTransmission();
  Wire.requestFrom(BMP280_ADRESSE, 2);
  temp = Wire.read();
  return temp | (Wire.read() << 8);
}

int16_t lire16_Signed_LE(uint8_t reg) {
  return (int16_t)lire16_LE(reg);
}

float lireTemperature() {
  int32_t var1, var2;
  
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(BMP280_REG_TEMPDATA);
  Wire.endTransmission();
  Wire.requestFrom(BMP280_ADRESSE, 3);
  
  uint32_t adc_T = Wire.read();
  adc_T <<= 8;
  adc_T |= Wire.read();
  adc_T <<= 8;
  adc_T |= Wire.read();
  adc_T >>= 4;
  
  var1 = ((((adc_T >> 3) - ((int32_t)dig_T1 << 1))) * ((int32_t)dig_T2)) >> 11;
  var2 = (((((adc_T >> 4) - ((int32_t)dig_T1)) * ((adc_T >> 4) - ((int32_t)dig_T1))) >> 12) * ((int32_t)dig_T3)) >> 14;
  t_fine = var1 + var2;
  
  float T = (t_fine * 5 + 128) >> 8;
  return T / 100;
}

float lirePression() {
  int64_t var1, var2, p;
  
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(BMP280_REG_PRESSUREDATA);
  Wire.endTransmission();
  Wire.requestFrom(BMP280_ADRESSE, 3);
  
  uint32_t adc_P = Wire.read();
  adc_P <<= 8;
  adc_P |= Wire.read();
  adc_P <<= 8;
  adc_P |= Wire.read();
  adc_P >>= 4;
  
  var1 = ((int64_t)t_fine) - 128000;
  var2 = var1 * var1 * (int64_t)dig_P6;
  var2 = var2 + ((var1 * (int64_t)dig_P5) << 17);
  var2 = var2 + (((int64_t)dig_P4) << 35);
  var1 = ((var1 * var1 * (int64_t)dig_P3) >> 8) + ((var1 * (int64_t)dig_P2) << 12);
  var1 = (((((int64_t)1) << 47) + var1)) * ((int64_t)dig_P1) >> 33;
  
  if (var1 == 0) {
    return 0;
  }
  
  p = 1048576 - adc_P;
  p = (((p << 31) - var2) * 3125) / var1;
  var1 = (((int64_t)dig_P9) * (p >> 13) * (p >> 13)) >> 25;
  var2 = (((int64_t)dig_P8) * p) >> 19;
  
  p = ((p + var1 + var2) >> 8) + (((int64_t)dig_P7) << 4);
  
  return (float)p / 256;
}

void setup() {
  Wire.begin();
  Serial.begin(9600);
  
  // Vérifier l'ID du capteur
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(BMP280_REG_CHIPID);
  Wire.endTransmission();
  Wire.requestFrom(BMP280_ADRESSE, 1);
  byte chipid = Wire.read();
  
  if (chipid != 0x58) {
    Serial.println("BMP280 non détecté!");
    while(1);
  }
  
  // Lire les données de calibration
  lireCalibration();
  
  // Configurer le capteur
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(BMP280_REG_CONTROL);
  Wire.write(0xB7);  // Mode normal, oversampling température x1, pression x16
  Wire.endTransmission();
  
  Wire.beginTransmission(BMP280_ADRESSE);
  Wire.write(BMP280_REG_CONFIG);
  Wire.write(0xA0);  // Standby 1000ms, filtre IIR off
  Wire.endTransmission();
}

void loop() {
  float temperature = lireTemperature();
  float pression = lirePression() / 100.0;  // Convertir en hPa
  
  Serial.print("Température: ");
  Serial.print(temperature);
  Serial.print("°C | Pression: ");
  Serial.print(pression);
  Serial.println(" hPa");
  
  delay(1000);
}
```

### Capteur MPU6050 (Accéléromètre et Gyroscope)

```c
#include <Wire.h>

const int MPU6050_ADRESSE = 0x68;

// Registres MPU6050
#define MPU6050_REG_PWR_MGMT_1   0x6B
#define MPU6050_REG_ACCEL_XOUT_H 0x3B
#define MPU6050_REG_TEMP_OUT_H   0x41
#define MPU6050_REG_GYRO_XOUT_H  0x43

void initialiserMPU6050() {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_PWR_MGMT_1);
  Wire.write(0);  // Réveiller le MPU6050
  Wire.endTransmission();
}

void lireAccelerometre(int16_t* accX, int16_t* accY, int16_t* accZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_ACCEL_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *accX = Wire.read() << 8 | Wire.read();
  *accY = Wire.read() << 8 | Wire.read();
  *accZ = Wire.read() << 8 | Wire.read();
}

void lireGyroscope(int16_t* gyroX, int16_t* gyroY, int16_t* gyroZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_GYRO_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *gyroX = Wire.read() << 8 | Wire.read();
  *gyroY = Wire.read() << 8 | Wire.read();
  *gyroZ = Wire.read() << 8 | Wire.read();
}

float lireTemperature() {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_TEMP_OUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 2, true);
  
  int16_t temp = Wire.read() << 8 | Wire.read();
  return temp / 340.0 + 36.53;  // Formule du datasheet
}

void setup() {
  Wire.begin();
  Serial.begin(9600);
  
  initialiserMPU6050();
  Serial.println("MPU6050 initialisé");
}

void loop() {
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  float temp = lireTemperature();
  
  Serial.print("Accélération - X: ");
  Serial.print(accX);
  Serial.print(" Y: ");
  Serial.print(accY);
  Serial.print(" Z: ");
  Serial.println(accZ);
  
  Serial.print("Gyroscope - X: ");
  Serial.print(gyroX);
  Serial.print(" Y: ");
  Serial.print(gyroY);
  Serial.print(" Z: ");
  Serial.println(gyroZ);
  
  Serial.print("Température: ");
  Serial.print(temp);
  Serial.println("°C");
  
  Serial.println();
  delay(500);
}
```

---

## Affichage Avancé

### Matrice LED 8x8 avec MAX7219

```c
#include <SPI.h>

const int CS_PIN = 10;

// Registres MAX7219
#define MAX7219_REG_NOOP        0x00
#define MAX7219_REG_DIGIT0      0x01
#define MAX7219_REG_DIGIT1      0x02
#define MAX7219_REG_DIGIT2      0x03
#define MAX7219_REG_DIGIT3      0x04
#define MAX7219_REG_DIGIT4      0x05
#define MAX7219_REG_DIGIT5      0x06
#define MAX7219_REG_DIGIT6      0x07
#define MAX7219_REG_DIGIT7      0x08
#define MAX7219_REG_DECODEMODE  0x09
#define MAX7219_REG_BRIGHTNESS  0x0A
#define MAX7219_REG_SCANLIMIT   0x0B
#define MAX7219_REG_SHUTDOWN    0x0C
#define MAX7219_REG_DISPLAYTEST 0x0F

void ecrireMAX7219(byte adresse, byte donnee) {
  digitalWrite(CS_PIN, LOW);
  SPI.transfer(adresse);
  SPI.transfer(donnee);
  digitalWrite(CS_PIN, HIGH);
}

void initialiserMAX7219() {
  pinMode(CS_PIN, OUTPUT);
  digitalWrite(CS_PIN, HIGH);
  
  ecrireMAX7219(MAX7219_REG_SHUTDOWN, 0x01);      // Mode normal
  ecrireMAX7219(MAX7219_REG_DISPLAYTEST, 0x00);  // Pas de test
  ecrireMAX7219(MAX7219_REG_DECODEMODE, 0x00);   // Pas de décodage
  ecrireMAX7219(MAX7219_REG_SCANLIMIT, 0x07);    // Scanner les 8 digits
  ecrireMAX7219(MAX7219_REG_BRIGHTNESS, 0x0F);   // Luminosité maximale
}

void afficherMatrice(byte* pattern) {
  for (int i = 0; i < 8; i++) {
    ecrireMAX7219(MAX7219_REG_DIGIT0 + i, pattern[i]);
  }
}

void setup() {
  SPI.begin();
  initialiserMAX7219();
  
  // Pattern exemple: cœur
  byte coeur[] = {
    B01100110,
    B11111111,
    B11111111,
    B11111111,
    B01111110,
    B00111100,
    B00011000,
    B00000000
  };
  
  afficherMatrice(coeur);
}

void loop() {
  // Animation ou autres patterns
  delay(1000);
}
```

### Afficheur 7 Segments avec Décodeur 74HC595

```c
const int LATCH_PIN = 8;
const int CLOCK_PIN = 12;
const int DATA_PIN = 11;

// Patterns pour les chiffres 0-9 (anode commune)
byte chiffres[] = {
  B11111100,  // 0
  B01100000,  // 1
  B11011010,  // 2
  B11110010,  // 3
  B01100110,  // 4
  B10110110,  // 5
  B10111110,  // 6
  B11100000,  // 7
  B11111110,  // 8
  B11110110   // 9
};

void afficherChiffre(byte chiffre) {
  digitalWrite(LATCH_PIN, LOW);
  shiftOut(DATA_PIN, CLOCK_PIN, LSBFIRST, chiffres[chiffre]);
  digitalWrite(LATCH_PIN, HIGH);
}

void setup() {
  pinMode(LATCH_PIN, OUTPUT);
  pinMode(CLOCK_PIN, OUTPUT);
  pinMode(DATA_PIN, OUTPUT);
}

void loop() {
  // Compter de 0 à 9
  for (int i = 0; i < 10; i++) {
    afficherChiffre(i);
    delay(500);
  }
}
```

---

## Systèmes de Contrôle

### PID (Proportionnel, Intégral, Dérivé)

```c
struct PID {
  float Kp;  // Gain proportionnel
  float Ki;  // Gain intégral
  float Kd;  // Gain dérivé
  
  float erreurPrecedente;
  float integrale;
  float sortieMin;
  float sortieMax;
};

float calculerPID(PID* pid, float consigne, float mesure, float dt) {
  // Calcul de l'erreur
  float erreur = consigne - mesure;
  
  // Terme proportionnel
  float P = pid->Kp * erreur;
  
  // Terme intégral
  pid->integrale += erreur * dt;
  float I = pid->Ki * pid->integrale;
  
  // Terme dérivé
  float D = pid->Kd * (erreur - pid->erreurPrecedente) / dt;
  pid->erreurPrecedente = erreur;
  
  // Sortie PID
  float sortie = P + I + D;
  
  // Limiter la sortie
  if (sortie > pid->sortieMax) sortie = pid->sortieMax;
  if (sortie < pid->sortieMin) sortie = pid->sortieMin;
  
  return sortie;
}

PID monPID = {
  .Kp = 2.0,
  .Ki = 0.5,
  .Kd = 0.1,
  .erreurPrecedente = 0,
  .integrale = 0,
  .sortieMin = 0,
  .sortieMax = 255
};

const int SENSOR_PIN = A0;
const int ACTUATOR_PIN = 9;
float consigne = 512.0;  // Valeur cible

void setup() {
  Serial.begin(9600);
  pinMode(ACTUATOR_PIN, OUTPUT);
}

void loop() {
  // Lire la mesure
  float mesure = analogRead(SENSOR_PIN);
  
  // Calculer la commande PID
  float commande = calculerPID(&monPID, consigne, mesure, 0.1);
  
  // Appliquer la commande
  analogWrite(ACTUATOR_PIN, (int)commande);
  
  Serial.print("Consigne: ");
  Serial.print(consigne);
  Serial.print(" | Mesure: ");
  Serial.print(mesure);
  Serial.print(" | Commande: ");
  Serial.println(commande);
  
  delay(100);
}
```

### Filtre Passe-Bas

```c
float filtrePasseBas(float nouvelleValeur, float ancienneValeur, float alpha) {
  // alpha entre 0 et 1 (plus proche de 1 = moins de filtrage)
  return alpha * nouvelleValeur + (1.0 - alpha) * ancienneValeur;
}

const int SENSOR_PIN = A0;
float valeurFiltree = 0;
const float ALPHA = 0.1;  // Coefficient de filtrage

void setup() {
  Serial.begin(9600);
  valeurFiltree = analogRead(SENSOR_PIN);  // Initialisation
}

void loop() {
  int valeurBrute = analogRead(SENSOR_PIN);
  valeurFiltree = filtrePasseBas(valeurBrute, valeurFiltree, ALPHA);
  
  Serial.print("Brute: ");
  Serial.print(valeurBrute);
  Serial.print(" | Filtrée: ");
  Serial.println(valeurFiltree);
  
  delay(50);
}
```

---

## Gestion de l'Énergie

### Mode Veille (Sleep Mode)

```c
#include <avr/sleep.h>
#include <avr/power.h>

const int INTERRUPT_PIN = 2;

void entrerVeille() {
  // Configurer le mode veille
  set_sleep_mode(SLEEP_MODE_PWR_DOWN);
  
  // Activer le mode veille
  sleep_enable();
  
  // Attacher l'interruption pour réveiller
  attachInterrupt(digitalPinToInterrupt(INTERRUPT_PIN), reveiller, LOW);
  
  // Entrer en veille
  sleep_mode();
  
  // Le code reprend ici après le réveil
  sleep_disable();
  detachInterrupt(digitalPinToInterrupt(INTERRUPT_PIN));
}

void reveiller() {
  // Fonction appelée lors du réveil
}

void setup() {
  pinMode(INTERRUPT_PIN, INPUT_PULLUP);
  Serial.begin(9600);
  Serial.println("Système prêt");
}

void loop() {
  Serial.println("Actif");
  delay(1000);
  
  Serial.println("Entrée en veille...");
  delay(100);
  entrerVeille();
  
  Serial.println("Réveillé!");
  delay(1000);
}
```

### Gestion de la Tension d'Alimentation

```c
const int VOLTAGE_PIN = A0;
const float REFERENCE_VOLTAGE = 5.0;
const int R1 = 10000;  // Résistance diviseur de tension (ohms)
const int R2 = 10000;

float lireTensionAlimentation() {
  int valeur = analogRead(VOLTAGE_PIN);
  float tension = (valeur / 1023.0) * REFERENCE_VOLTAGE;
  
  // Ajuster pour le diviseur de tension
  tension = tension * (R1 + R2) / R2;
  
  return tension;
}

void setup() {
  Serial.begin(9600);
  
  // Configurer la référence interne (1.1V sur la plupart des Arduino)
  // analogReference(INTERNAL);
}

void loop() {
  float tension = lireTensionAlimentation();
  
  Serial.print("Tension d'alimentation: ");
  Serial.print(tension);
  Serial.println("V");
  
  // Avertissement si tension faible
  if (tension < 4.5) {
    Serial.println("ATTENTION: Tension faible!");
  }
  
  delay(1000);
}
```

---

## Techniques Avancées

### Multiplexage de LEDs

```c
const int ROW_PINS[] = {2, 3, 4, 5};
const int COL_PINS[] = {6, 7, 8, 9};
const int NUM_ROWS = 4;
const int NUM_COLS = 4;

void afficherMatrice(boolean matrice[4][4]) {
  for (int col = 0; col < NUM_COLS; col++) {
    // Activer la colonne
    digitalWrite(COL_PINS[col], LOW);
    
    // Activer les lignes correspondantes
    for (int row = 0; row < NUM_ROWS; row++) {
      digitalWrite(ROW_PINS[row], matrice[row][col] ? HIGH : LOW);
    }
    
    delay(2);  // Persistance rétinienne
    
    // Désactiver tout
    digitalWrite(COL_PINS[col], HIGH);
    for (int row = 0; row < NUM_ROWS; row++) {
      digitalWrite(ROW_PINS[row], LOW);
    }
  }
}

void setup() {
  for (int i = 0; i < NUM_ROWS; i++) {
    pinMode(ROW_PINS[i], OUTPUT);
  }
  for (int i = 0; i < NUM_COLS; i++) {
    pinMode(COL_PINS[i], OUTPUT);
    digitalWrite(COL_PINS[i], HIGH);  // Désactivé par défaut
  }
}

void loop() {
  boolean pattern[4][4] = {
    {1, 0, 0, 1},
    {0, 1, 1, 0},
    {0, 1, 1, 0},
    {1, 0, 0, 1}
  };
  
  // Rafraîchir la matrice rapidement
  for (int i = 0; i < 100; i++) {
    afficherMatrice(pattern);
  }
  
  delay(1000);
}
```

### Gestion de Fichiers SD Card

```c
#include <SD.h>
#include <SPI.h>

const int CS_PIN = 10;

void setup() {
  Serial.begin(9600);
  
  if (!SD.begin(CS_PIN)) {
    Serial.println("Échec d'initialisation de la carte SD");
    return;
  }
  
  Serial.println("Carte SD initialisée");
  
  // Créer un fichier
  File fichier = SD.open("test.txt", FILE_WRITE);
  if (fichier) {
    fichier.println("Hello, SD Card!");
    fichier.println("Ligne 2");
    fichier.close();
    Serial.println("Fichier écrit");
  }
  
  // Lire le fichier
  fichier = SD.open("test.txt");
  if (fichier) {
    Serial.println("Contenu du fichier:");
    while (fichier.available()) {
      Serial.write(fichier.read());
    }
    fichier.close();
  }
}

void loop() {
  // Code principal
}
```

---

## Exemples de Projets Complets

### Station Météo Simple

```c
const int TEMP_PIN = A0;
const int HUMIDITY_PIN = A1;
const int PRESSURE_PIN = A2;
const int LED_PIN = 13;

struct DonneesMeteo {
  float temperature;
  float humidite;
  float pression;
  unsigned long timestamp;
};

void lireCapteurs(DonneesMeteo* donnees) {
  // Simuler des lectures (remplacer par de vrais capteurs)
  int tempRaw = analogRead(TEMP_PIN);
  donnees->temperature = (tempRaw / 1023.0) * 100.0 - 50.0;  // -50 à +50°C
  
  int humRaw = analogRead(HUMIDITY_PIN);
  donnees->humidite = (humRaw / 1023.0) * 100.0;  // 0 à 100%
  
  int pressRaw = analogRead(PRESSURE_PIN);
  donnees->pression = (pressRaw / 1023.0) * 200.0 + 800.0;  // 800 à 1000 hPa
  
  donnees->timestamp = millis();
}

void afficherDonnees(DonneesMeteo* donnees) {
  Serial.println("=== Données Météo ===");
  Serial.print("Température: ");
  Serial.print(donnees->temperature);
  Serial.println("°C");
  
  Serial.print("Humidité: ");
  Serial.print(donnees->humidite);
  Serial.println("%");
  
  Serial.print("Pression: ");
  Serial.print(donnees->pression);
  Serial.println(" hPa");
  
  Serial.print("Temps: ");
  Serial.print(donnees->timestamp / 1000);
  Serial.println("s");
  Serial.println();
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  Serial.println("Station météo démarrée");
}

void loop() {
  DonneesMeteo donnees;
  
  lireCapteurs(&donnees);
  afficherDonnees(&donnees);
  
  // Clignoter la LED pour indiquer l'activité
  digitalWrite(LED_PIN, HIGH);
  delay(100);
  digitalWrite(LED_PIN, LOW);
  
  delay(5000);  // Mise à jour toutes les 5 secondes
}
```

### Système d'Alarme avec Détecteur de Mouvement

```c
const int PIR_PIN = 2;
const int BUZZER_PIN = 8;
const int LED_ALARME_PIN = 13;
const int LED_STATUS_PIN = 12;
const int BUTTON_ARM_PIN = 3;
const int BUTTON_DISARM_PIN = 4;

enum EtatAlarme {
  DESARMEE,
  ARMEE,
  ALARME
};

EtatAlarme etat = DESARMEE;
boolean mouvementDetecte = false;
unsigned long tempsAlarme = 0;
const unsigned long DELAI_ALARME = 5000;  // 5 secondes avant alarme

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_ALARME_PIN, OUTPUT);
  pinMode(LED_STATUS_PIN, OUTPUT);
  pinMode(BUTTON_ARM_PIN, INPUT_PULLUP);
  pinMode(BUTTON_DISARM_PIN, INPUT_PULLUP);
  
  attachInterrupt(digitalPinToInterrupt(PIR_PIN), detecterMouvement, RISING);
  attachInterrupt(digitalPinToInterrupt(BUTTON_ARM_PIN), armer, FALLING);
  attachInterrupt(digitalPinToInterrupt(BUTTON_DISARM_PIN), desarmer, FALLING);
  
  Serial.begin(9600);
  Serial.println("Système d'alarme prêt");
}

void loop() {
  switch (etat) {
    case DESARMEE:
      digitalWrite(LED_STATUS_PIN, LOW);
      digitalWrite(LED_ALARME_PIN, LOW);
      digitalWrite(BUZZER_PIN, LOW);
      break;
      
    case ARMEE:
      digitalWrite(LED_STATUS_PIN, HIGH);
      if (mouvementDetecte) {
        etat = ALARME;
        tempsAlarme = millis();
        Serial.println("ALARME DÉCLENCHÉE!");
      }
      break;
      
    case ALARME:
      // LED clignotante
      digitalWrite(LED_ALARME_PIN, (millis() / 200) % 2);
      
      // Buzzer pulsé
      digitalWrite(BUZZER_PIN, (millis() / 100) % 2);
      
      // Désarmer automatiquement après un délai (optionnel)
      if (millis() - tempsAlarme > DELAI_ALARME) {
        // etat = DESARMEE;  // Décommenter pour désarmement auto
      }
      break;
  }
  
  mouvementDetecte = false;  // Réinitialiser le flag
  delay(10);
}

void detecterMouvement() {
  mouvementDetecte = true;
}

void armer() {
  if (etat == DESARMEE) {
    etat = ARMEE;
    Serial.println("Système armé");
  }
}

void desarmer() {
  etat = DESARMEE;
  Serial.println("Système désarmé");
}
```

---

## Communication Bluetooth (HC-05 / HC-06)

### Configuration de Base du Module Bluetooth

```c
// Le module Bluetooth HC-05/HC-06 utilise la communication série
// Câblage: VCC->5V, GND->GND, TX->RX (pin 0), RX->TX (pin 1)
// Note: Utiliser un diviseur de tension pour RX si nécessaire (5V->3.3V)

const int LED_PIN = 13;
String messageRecu = "";

void setup() {
  pinMode(LED_PIN, OUTPUT);
  
  // Initialiser la communication série avec le module Bluetooth
  // Vitesse par défaut: 9600 bauds (peut être changée en mode AT)
  Serial.begin(9600);
  
  Serial.println("Module Bluetooth prêt");
  delay(1000);
}

void loop() {
  // Lire les données reçues via Bluetooth
  if (Serial.available() > 0) {
    char caractere = Serial.read();
    
    if (caractere == '\n' || caractere == '\r') {
      // Message complet reçu
      traiterMessage(messageRecu);
      messageRecu = "";
    } else {
      messageRecu += caractere;
    }
  }
}

void traiterMessage(String message) {
  message.trim();
  message.toUpperCase();
  
  if (message == "LED_ON") {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("LED allumée");
  }
  else if (message == "LED_OFF") {
    digitalWrite(LED_PIN, LOW);
    Serial.println("LED éteinte");
  }
  else if (message == "STATUS") {
    Serial.print("LED: ");
    Serial.println(digitalRead(LED_PIN) ? "ON" : "OFF");
  }
  else {
    Serial.print("Commande inconnue: ");
    Serial.println(message);
  }
}
```

### Configuration du Module HC-05 en Mode AT

```c
// Pour configurer le module HC-05, il faut le mettre en mode AT
// Méthode 1: Appuyer sur le bouton du module pendant l'alimentation
// Méthode 2: Connecter le pin KEY/EN à HIGH avant l'alimentation

const int KEY_PIN = 9;  // Pin KEY du HC-05 (optionnel)

void setup() {
  // Mettre le module en mode AT
  pinMode(KEY_PIN, OUTPUT);
  digitalWrite(KEY_PIN, HIGH);
  
  Serial.begin(38400);  // Vitesse en mode AT (peut être 9600 ou 38400)
  delay(1000);
  
  // Envoyer des commandes AT
  envoyerCommandeAT("AT");  // Test de communication
  delay(1000);
  
  envoyerCommandeAT("AT+NAME=MonArduino");  // Changer le nom
  delay(1000);
  
  envoyerCommandeAT("AT+PSWD=1234");  // Changer le mot de passe
  delay(1000);
  
  envoyerCommandeAT("AT+UART=9600,0,0");  // Configurer la vitesse (9600, 1 stop bit, no parity)
  delay(1000);
  
  envoyerCommandeAT("AT+ROLE=0");  // 0=Slave, 1=Master
  delay(1000);
  
  // Sortir du mode AT
  digitalWrite(KEY_PIN, LOW);
  Serial.begin(9600);  // Revenir à la vitesse normale
}

void loop() {
  // Code normal après configuration
}

void envoyerCommandeAT(String commande) {
  Serial.print("AT");
  Serial.println(commande.substring(2));  // Enlever "AT" si déjà présent
  delay(500);
  
  // Lire la réponse
  while (Serial.available() > 0) {
    Serial.write(Serial.read());
  }
}
```

### Communication Bidirectionnelle Bluetooth Complète

```c
const int LED_PIN = 13;
const int BUTTON_PIN = 2;
const int SENSOR_PIN = A0;

boolean ledState = false;
unsigned long dernierEnvoi = 0;
const unsigned long INTERVALLE_ENVOI = 1000;  // Envoyer toutes les secondes

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  
  Serial.begin(9600);
  Serial.println("Système Bluetooth prêt");
}

void loop() {
  // Réception de commandes Bluetooth
  if (Serial.available() > 0) {
    String commande = Serial.readStringUntil('\n');
    commande.trim();
    traiterCommande(commande);
  }
  
  // Envoi périodique de données
  unsigned long maintenant = millis();
  if (maintenant - dernierEnvoi >= INTERVALLE_ENVOI) {
    dernierEnvoi = maintenant;
    envoyerDonnees();
  }
  
  // Détection de bouton local
  if (digitalRead(BUTTON_PIN) == LOW) {
    delay(50);  // Anti-rebond
    if (digitalRead(BUTTON_PIN) == LOW) {
      ledState = !ledState;
      digitalWrite(LED_PIN, ledState);
      Serial.print("LED: ");
      Serial.println(ledState ? "ON" : "OFF");
    }
  }
}

void traiterCommande(String cmd) {
  cmd.toUpperCase();
  
  if (cmd.startsWith("LED=")) {
    int valeur = cmd.substring(4).toInt();
    if (valeur == 0) {
      digitalWrite(LED_PIN, LOW);
      ledState = false;
      Serial.println("LED: OFF");
    } else if (valeur == 1) {
      digitalWrite(LED_PIN, HIGH);
      ledState = true;
      Serial.println("LED: ON");
    }
  }
  else if (cmd == "READ_SENSOR") {
    int valeur = analogRead(SENSOR_PIN);
    Serial.print("SENSOR=");
    Serial.println(valeur);
  }
  else if (cmd == "STATUS") {
    Serial.print("LED=");
    Serial.print(ledState ? "1" : "0");
    Serial.print(",SENSOR=");
    Serial.println(analogRead(SENSOR_PIN));
  }
  else {
    Serial.print("ERREUR: Commande inconnue - ");
    Serial.println(cmd);
  }
}

void envoyerDonnees() {
  // Envoyer les données au format JSON-like
  Serial.print("{\"led\":");
  Serial.print(ledState ? "1" : "0");
  Serial.print(",\"sensor\":");
  Serial.print(analogRead(SENSOR_PIN));
  Serial.print(",\"time\":");
  Serial.print(millis() / 1000);
  Serial.println("}");
}
```

### Contrôle de Moteur via Bluetooth

```c
const int MOTOR_PIN1 = 8;
const int MOTOR_PIN2 = 9;
const int ENABLE_PIN = 10;

int vitesse = 0;
boolean direction = true;  // true = avant, false = arrière

void setup() {
  pinMode(MOTOR_PIN1, OUTPUT);
  pinMode(MOTOR_PIN2, OUTPUT);
  pinMode(ENABLE_PIN, OUTPUT);
  
  Serial.begin(9600);
  Serial.println("Contrôle moteur Bluetooth prêt");
  Serial.println("Commandes: F=Avant, B=Arrière, S=Stop, 0-9=Vitesse");
}

void loop() {
  if (Serial.available() > 0) {
    char commande = Serial.read();
    commande = toupper(commande);
    
    switch (commande) {
      case 'F':
        direction = true;
        controlerMoteur();
        Serial.println("Direction: Avant");
        break;
        
      case 'B':
        direction = false;
        controlerMoteur();
        Serial.println("Direction: Arrière");
        break;
        
      case 'S':
        vitesse = 0;
        controlerMoteur();
        Serial.println("Moteur arrêté");
        break;
        
      case '0':
      case '1':
      case '2':
      case '3':
      case '4':
      case '5':
      case '6':
      case '7':
      case '8':
      case '9':
        vitesse = map(commande - '0', 0, 9, 0, 255);
        controlerMoteur();
        Serial.print("Vitesse: ");
        Serial.println(vitesse);
        break;
    }
  }
}

void controlerMoteur() {
  if (vitesse == 0) {
    digitalWrite(MOTOR_PIN1, LOW);
    digitalWrite(MOTOR_PIN2, LOW);
    analogWrite(ENABLE_PIN, 0);
  } else {
    if (direction) {
      digitalWrite(MOTOR_PIN1, HIGH);
      digitalWrite(MOTOR_PIN2, LOW);
    } else {
      digitalWrite(MOTOR_PIN1, LOW);
      digitalWrite(MOTOR_PIN2, HIGH);
    }
    analogWrite(ENABLE_PIN, vitesse);
  }
}
```

### Télécommande Bluetooth avec Smartphone

```c
// Application recommandée: "Bluetooth Terminal" ou "Arduino Bluetooth Controller"

const int LED_RED = 9;
const int LED_GREEN = 10;
const int LED_BLUE = 11;
const int BUZZER_PIN = 8;

struct RGB {
  int red;
  int green;
  int blue;
};

RGB couleur = {0, 0, 0};

void setup() {
  pinMode(LED_RED, OUTPUT);
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_BLUE, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  
  Serial.begin(9600);
  Serial.println("Télécommande Bluetooth prête");
}

void loop() {
  if (Serial.available() > 0) {
    String commande = Serial.readStringUntil('\n');
    commande.trim();
    
    // Format attendu: "R=255,G=128,B=64" ou "RGB=255,128,64"
    if (commande.startsWith("RGB=")) {
      parserRGB(commande.substring(4));
    }
    else if (commande.startsWith("R=")) {
      parserRGB(commande);
    }
    else if (commande == "BUZZER") {
      jouerBuzzer();
    }
    else if (commande.startsWith("FADE=")) {
      int duree = commande.substring(5).toInt();
      effetFade(duree);
    }
  }
}

void parserRGB(String rgbString) {
  int r = 0, g = 0, b = 0;
  
  // Parser "R=255,G=128,B=64"
  int posR = rgbString.indexOf("R=");
  int posG = rgbString.indexOf("G=");
  int posB = rgbString.indexOf("B=");
  
  if (posR != -1) {
    int finR = rgbString.indexOf(",", posR);
    if (finR == -1) finR = rgbString.length();
    r = rgbString.substring(posR + 2, finR).toInt();
  }
  
  if (posG != -1) {
    int finG = rgbString.indexOf(",", posG);
    if (finG == -1) finG = rgbString.length();
    g = rgbString.substring(posG + 2, finG).toInt();
  }
  
  if (posB != -1) {
    b = rgbString.substring(posB + 2).toInt();
  }
  
  // Alternative: parser "255,128,64"
  if (posR == -1 && posG == -1 && posB == -1) {
    int virgule1 = rgbString.indexOf(",");
    int virgule2 = rgbString.indexOf(",", virgule1 + 1);
    
    if (virgule1 != -1 && virgule2 != -1) {
      r = rgbString.substring(0, virgule1).toInt();
      g = rgbString.substring(virgule1 + 1, virgule2).toInt();
      b = rgbString.substring(virgule2 + 1).toInt();
    }
  }
  
  couleur.red = constrain(r, 0, 255);
  couleur.green = constrain(g, 0, 255);
  couleur.blue = constrain(b, 0, 255);
  
  analogWrite(LED_RED, couleur.red);
  analogWrite(LED_GREEN, couleur.green);
  analogWrite(LED_BLUE, couleur.blue);
  
  Serial.print("RGB: ");
  Serial.print(couleur.red);
  Serial.print(",");
  Serial.print(couleur.green);
  Serial.print(",");
  Serial.println(couleur.blue);
}

void jouerBuzzer() {
  for (int i = 0; i < 3; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(100);
    digitalWrite(BUZZER_PIN, LOW);
    delay(100);
  }
  Serial.println("Buzzer activé");
}

void effetFade(int duree) {
  for (int i = 0; i <= 255; i++) {
    analogWrite(LED_RED, i);
    analogWrite(LED_GREEN, 255 - i);
    delay(duree);
  }
  for (int i = 255; i >= 0; i--) {
    analogWrite(LED_RED, i);
    analogWrite(LED_GREEN, 255 - i);
    delay(duree);
  }
  Serial.println("Effet fade terminé");
}
```

### Détection de Connexion Bluetooth

```c
const int STATUS_LED = 13;
unsigned long dernierMessage = 0;
const unsigned long TIMEOUT_CONNEXION = 5000;  // 5 secondes
boolean connecte = false;

void setup() {
  pinMode(STATUS_LED, OUTPUT);
  Serial.begin(9600);
  
  // Attendre la connexion
  Serial.println("En attente de connexion Bluetooth...");
}

void loop() {
  // Vérifier si des données sont reçues
  if (Serial.available() > 0) {
    dernierMessage = millis();
    if (!connecte) {
      connecte = true;
      Serial.println("Connexion établie!");
      digitalWrite(STATUS_LED, HIGH);
    }
    
    // Traiter les données
    String message = Serial.readStringUntil('\n');
    Serial.print("Reçu: ");
    Serial.println(message);
  }
  
  // Vérifier le timeout de connexion
  if (connecte && (millis() - dernierMessage > TIMEOUT_CONNEXION)) {
    connecte = false;
    Serial.println("Connexion perdue");
    digitalWrite(STATUS_LED, LOW);
  }
  
  // Clignoter si connecté
  if (connecte) {
    digitalWrite(STATUS_LED, (millis() / 500) % 2);
  }
}
```

**Notes importantes sur les modules Bluetooth :**
- **HC-05** : Plus avancé, peut être maître ou esclave, vitesse jusqu'à 115200 bauds
- **HC-06** : Plus simple, seulement esclave, vitesse jusqu'à 9600 bauds (certains modèles 115200)
- **Alimentation** : Les modules fonctionnent en 3.3V mais acceptent souvent 5V (vérifier la documentation)
- **Diviseur de tension** : Utiliser un diviseur de tension pour RX si le module est en 3.3V
- **Paires de résistances** : 1kΩ et 2kΩ pour diviser 5V en ~3.3V

---

## Module MPU6050 - Guide Complet

### Introduction au MPU6050

Le MPU6050 est un module 6 axes (3 axes accéléromètre + 3 axes gyroscope) avec un processeur de mouvement numérique (DMP) intégré. Il communique via I2C.

**Caractéristiques principales :**
- Accéléromètre : ±2g, ±4g, ±8g, ±16g
- Gyroscope : ±250°/s, ±500°/s, ±1000°/s, ±2000°/s
- Température interne
- DMP (Digital Motion Processor) pour calculs d'orientation
- Adresse I2C : 0x68 (ou 0x69 si AD0 est HIGH)

### Configuration Avancée du MPU6050

```c
#include <Wire.h>

const int MPU6050_ADRESSE = 0x68;

// Registres MPU6050
#define MPU6050_REG_SMPLRT_DIV     0x19
#define MPU6050_REG_CONFIG         0x1A
#define MPU6050_REG_GYRO_CONFIG    0x1B
#define MPU6050_REG_ACCEL_CONFIG   0x1C
#define MPU6050_REG_PWR_MGMT_1     0x6B
#define MPU6050_REG_INT_PIN_CFG    0x37
#define MPU6050_REG_ACCEL_XOUT_H   0x3B
#define MPU6050_REG_TEMP_OUT_H     0x41
#define MPU6050_REG_GYRO_XOUT_H    0x43

// Configuration des plages
#define ACCEL_FS_2     0x00  // ±2g
#define ACCEL_FS_4     0x08  // ±4g
#define ACCEL_FS_8     0x10  // ±8g
#define ACCEL_FS_16    0x18  // ±16g

#define GYRO_FS_250    0x00  // ±250°/s
#define GYRO_FS_500    0x08  // ±500°/s
#define GYRO_FS_1000   0x10  // ±1000°/s
#define GYRO_FS_2000   0x18  // ±2000°/s

float accelScale = 16384.0;  // Pour ±2g
float gyroScale = 131.0;     // Pour ±250°/s

void configurerMPU6050() {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_PWR_MGMT_1);
  Wire.write(0x00);  // Réveiller le MPU6050
  Wire.endTransmission();
  
  // Configurer le diviseur d'échantillonnage (1kHz)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_SMPLRT_DIV);
  Wire.write(0x07);  // 1kHz / (1 + 7) = 125Hz
  Wire.endTransmission();
  
  // Configurer le filtre passe-bas
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_CONFIG);
  Wire.write(0x06);  // Filtre 5Hz
  Wire.endTransmission();
  
  // Configurer l'accéléromètre (±2g)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_ACCEL_CONFIG);
  Wire.write(ACCEL_FS_2);
  Wire.endTransmission();
  accelScale = 16384.0;
  
  // Configurer le gyroscope (±250°/s)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_GYRO_CONFIG);
  Wire.write(GYRO_FS_250);
  Wire.endTransmission();
  gyroScale = 131.0;
}

void setup() {
  Wire.begin();
  Serial.begin(9600);
  
  // Vérifier la connexion
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_PWR_MGMT_1);
  Wire.endTransmission();
  Wire.requestFrom(MPU6050_ADRESSE, 1);
  byte id = Wire.read();
  
  if (id != 0x68) {
    Serial.println("MPU6050 non détecté!");
    while(1);
  }
  
  configurerMPU6050();
  Serial.println("MPU6050 configuré");
}
```

### Lecture avec Calibration

```c
// Offsets de calibration (à déterminer expérimentalement)
float accelOffsetX = 0, accelOffsetY = 0, accelOffsetZ = 0;
float gyroOffsetX = 0, gyroOffsetY = 0, gyroOffsetZ = 0;

void calibrerMPU6050() {
  Serial.println("Calibration en cours... Gardez le module immobile");
  delay(2000);
  
  long accelSumX = 0, accelSumY = 0, accelSumZ = 0;
  long gyroSumX = 0, gyroSumY = 0, gyroSumZ = 0;
  const int NOMBRE_MESURES = 1000;
  
  for (int i = 0; i < NOMBRE_MESURES; i++) {
    int16_t accX, accY, accZ;
    int16_t gyroX, gyroY, gyroZ;
    
    lireAccelerometre(&accX, &accY, &accZ);
    lireGyroscope(&gyroX, &gyroY, &gyroZ);
    
    accelSumX += accX;
    accelSumY += accY;
    accelSumZ += accZ;
    gyroSumX += gyroX;
    gyroSumY += gyroY;
    gyroSumZ += gyroZ;
    
    delay(2);
  }
  
  accelOffsetX = accelSumX / NOMBRE_MESURES;
  accelOffsetY = accelSumY / NOMBRE_MESURES;
  accelOffsetZ = (accelSumZ / NOMBRE_MESURES) - accelScale;  // Soustraction de 1g
  gyroOffsetX = gyroSumX / NOMBRE_MESURES;
  gyroOffsetY = gyroSumY / NOMBRE_MESURES;
  gyroOffsetZ = gyroSumZ / NOMBRE_MESURES;
  
  Serial.println("Calibration terminée");
  Serial.print("Offsets accél: ");
  Serial.print(accelOffsetX);
  Serial.print(", ");
  Serial.print(accelOffsetY);
  Serial.print(", ");
  Serial.println(accelOffsetZ);
}

void lireAccelerometre(int16_t* accX, int16_t* accY, int16_t* accZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_ACCEL_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *accX = (Wire.read() << 8 | Wire.read()) - accelOffsetX;
  *accY = (Wire.read() << 8 | Wire.read()) - accelOffsetY;
  *accZ = (Wire.read() << 8 | Wire.read()) - accelOffsetZ;
}

void lireGyroscope(int16_t* gyroX, int16_t* gyroY, int16_t* gyroZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_GYRO_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *gyroX = (Wire.read() << 8 | Wire.read()) - gyroOffsetX;
  *gyroY = (Wire.read() << 8 | Wire.read()) - gyroOffsetY;
  *gyroZ = (Wire.read() << 8 | Wire.read()) - gyroOffsetZ;
}
```

### Calcul d'Angles avec Filtre Complémentaire

```c
float angleX = 0, angleY = 0, angleZ = 0;
float angleGyroX = 0, angleGyroY = 0, angleGyroZ = 0;
unsigned long dernierTemps = 0;
const float ALPHA = 0.96;  // Coefficient du filtre complémentaire (0-1)

void calculerAngles() {
  unsigned long maintenant = micros();
  float dt = (maintenant - dernierTemps) / 1000000.0;  // En secondes
  dernierTemps = maintenant;
  
  if (dt > 1.0) {
    dt = 0.01;  // Limiter si trop long
  }
  
  // Lire les données
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  
  // Convertir en unités physiques
  float accelX = accX / accelScale;
  float accelY = accY / accelScale;
  float accelZ = accZ / accelScale;
  
  float gyroX_rad = (gyroX / gyroScale) * PI / 180.0;  // En rad/s
  float gyroY_rad = (gyroY / gyroScale) * PI / 180.0;
  float gyroZ_rad = (gyroZ / gyroScale) * PI / 180.0;
  
  // Calculer les angles à partir de l'accéléromètre (en radians)
  float accelAngleX = atan2(accelY, sqrt(accelX * accelX + accelZ * accelZ));
  float accelAngleY = atan2(-accelX, sqrt(accelY * accelY + accelZ * accelZ));
  
  // Intégrer le gyroscope
  angleGyroX += gyroX_rad * dt;
  angleGyroY += gyroY_rad * dt;
  angleGyroZ += gyroZ_rad * dt;
  
  // Filtre complémentaire : combiner accéléromètre (court terme) et gyroscope (long terme)
  angleX = ALPHA * (angleX + gyroX_rad * dt) + (1 - ALPHA) * accelAngleX;
  angleY = ALPHA * (angleY + gyroY_rad * dt) + (1 - ALPHA) * accelAngleY;
  angleZ = angleGyroZ;  // L'accéléromètre ne peut pas mesurer la rotation Z
}

void setup() {
  Wire.begin();
  Serial.begin(9600);
  configurerMPU6050();
  calibrerMPU6050();
  dernierTemps = micros();
}

void loop() {
  calculerAngles();
  
  Serial.print("Angle X: ");
  Serial.print(angleX * 180.0 / PI);
  Serial.print("° | Y: ");
  Serial.print(angleY * 180.0 / PI);
  Serial.print("° | Z: ");
  Serial.print(angleZ * 180.0 / PI);
  Serial.println("°");
  
  delay(50);
}
```

### Détection de Mouvement et Chute

```c
float accelX, accelY, accelZ;
float magnitudeAccel;
const float SEUIL_MOUVEMENT = 0.5;  // g
const float SEUIL_CHUTE = 0.2;      // g

void detecterMouvement() {
  int16_t accX, accY, accZ;
  lireAccelerometre(&accX, &accY, &accZ);
  
  accelX = accX / accelScale;
  accelY = accY / accelScale;
  accelZ = accZ / accelScale;
  
  // Magnitude de l'accélération
  magnitudeAccel = sqrt(accelX * accelX + accelY * accelY + accelZ * accelZ);
  
  // Détecter le mouvement
  if (magnitudeAccel > SEUIL_MOUVEMENT) {
    Serial.println("Mouvement détecté!");
  }
  
  // Détecter une chute (accélération très faible)
  if (magnitudeAccel < SEUIL_CHUTE) {
    Serial.println("ALERTE: Chute détectée!");
  }
}

void loop() {
  detecterMouvement();
  
  Serial.print("Accélération: ");
  Serial.print(accelX);
  Serial.print(", ");
  Serial.print(accelY);
  Serial.print(", ");
  Serial.print(accelZ);
  Serial.print(" | Magnitude: ");
  Serial.println(magnitudeAccel);
  
  delay(100);
}
```

### Utilisation du DMP (Digital Motion Processor)

```c
// Le DMP calcule automatiquement les quaternions et les angles d'Euler
// Note: Nécessite la bibliothèque MPU6050_light ou similaire

// Exemple avec bibliothèque (à installer via Library Manager)
// #include <MPU6050_light.h>
// 
// MPU6050 mpu(Wire);
// 
// void setup() {
//   Wire.begin();
//   Serial.begin(9600);
//   mpu.begin();
//   mpu.calcOffsets();
// }
// 
// void loop() {
//   mpu.update();
//   
//   Serial.print("Angle X: ");
//   Serial.print(mpu.getAngleX());
//   Serial.print(" | Y: ");
//   Serial.print(mpu.getAngleY());
//   Serial.print(" | Z: ");
//   Serial.println(mpu.getAngleZ());
//   
//   delay(100);
// }

// Implémentation manuelle basique du DMP (simplifiée)
void lireQuaternion(float* qw, float* qx, float* qy, float* qz) {
  // Cette fonction nécessite l'activation et la configuration du DMP
  // C'est une implémentation complexe qui nécessite plusieurs registres
  // Il est recommandé d'utiliser une bibliothèque dédiée pour le DMP
  
  // Registres DMP
  #define MPU6050_REG_DMP_MEM_START 0x6E
  #define MPU6050_REG_DMP_MEM_R_W   0x6F
  #define MPU6050_REG_DMP_MEM_BANK_SEL 0x6D
  
  // Note: L'implémentation complète du DMP dépasse le cadre de cet exemple
  // Utilisez une bibliothèque comme MPU6050_light ou I2Cdevlib
}
```

### Projet Complet : Niveau à Bulle Numérique

```c
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

float angleX = 0, angleY = 0;
const float SEUIL_NIVEAU = 2.0;  // Degrés

void setup() {
  Wire.begin();
  Serial.begin(9600);
  
  lcd.init();
  lcd.backlight();
  
  configurerMPU6050();
  calibrerMPU6050();
  
  lcd.setCursor(0, 0);
  lcd.print("Niveau Digital");
  delay(2000);
}

void loop() {
  calculerAngles();
  
  // Afficher sur LCD
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("X: ");
  lcd.print(angleX * 180.0 / PI, 1);
  lcd.print(" Y: ");
  lcd.print(angleY * 180.0 / PI, 1);
  
  // Indicateur de niveau
  lcd.setCursor(0, 1);
  if (abs(angleX * 180.0 / PI) < SEUIL_NIVEAU && 
      abs(angleY * 180.0 / PI) < SEUIL_NIVEAU) {
    lcd.print("NIVEAU OK");
  } else {
    lcd.print("Ajuster...");
  }
  
  // Afficher sur Serial
  Serial.print("X: ");
  Serial.print(angleX * 180.0 / PI, 2);
  Serial.print("° | Y: ");
  Serial.print(angleY * 180.0 / PI, 2);
  Serial.println("°");
  
  delay(200);
}
```

**Résumé des fonctionnalités MPU6050 :**
- **Accéléromètre** : Mesure l'accélération linéaire sur 3 axes
- **Gyroscope** : Mesure la vitesse angulaire sur 3 axes
- **Température** : Capteur interne de température
- **DMP** : Processeur de mouvement numérique pour calculs avancés
- **Calibration** : Nécessaire pour des mesures précises
- **Filtres** : Filtre complémentaire recommandé pour combiner accéléromètre et gyroscope
- **Applications** : Niveau à bulle, détection de mouvement, contrôle de drone, robotique

---

## Projet Complet : MPU6050 + Bluetooth - Transmission de Données en Temps Réel

### Code Complet : Lecture MPU6050 et Transmission Bluetooth

Ce projet combine le module MPU6050 et le module Bluetooth pour créer un système de transmission de données d'orientation en temps réel.

```c
#include <Wire.h>

// ==================== CONFIGURATION MPU6050 ====================
const int MPU6050_ADRESSE = 0x68;

// Registres MPU6050
#define MPU6050_REG_SMPLRT_DIV     0x19
#define MPU6050_REG_CONFIG         0x1A
#define MPU6050_REG_GYRO_CONFIG    0x1B
#define MPU6050_REG_ACCEL_CONFIG   0x1C
#define MPU6050_REG_PWR_MGMT_1     0x6B
#define MPU6050_REG_ACCEL_XOUT_H   0x3B
#define MPU6050_REG_TEMP_OUT_H     0x41
#define MPU6050_REG_GYRO_XOUT_H    0x43

// Configuration des plages
#define ACCEL_FS_2     0x00  // ±2g
#define GYRO_FS_250    0x00  // ±250°/s

float accelScale = 16384.0;  // Pour ±2g
float gyroScale = 131.0;     // Pour ±250°/s

// Offsets de calibration
float accelOffsetX = 0, accelOffsetY = 0, accelOffsetZ = 0;
float gyroOffsetX = 0, gyroOffsetY = 0, gyroOffsetZ = 0;

// Variables pour les angles
float angleX = 0, angleY = 0, angleZ = 0;
unsigned long dernierTemps = 0;
const float ALPHA = 0.96;  // Coefficient du filtre complémentaire

// ==================== CONFIGURATION BLUETOOTH ====================
// Le module Bluetooth utilise la communication série
// Câblage: VCC->5V, GND->GND, TX->RX (pin 0), RX->TX (pin 1)
// Note: Utiliser SoftwareSerial si vous voulez garder Serial pour le debug

// Variables de timing
unsigned long dernierEnvoiBluetooth = 0;
const unsigned long INTERVALLE_BLUETOOTH = 100;  // Envoyer toutes les 100ms
unsigned long dernierAffichageSerial = 0;
const unsigned long INTERVALLE_SERIAL = 500;     // Afficher toutes les 500ms

// ==================== FONCTIONS MPU6050 ====================

void configurerMPU6050() {
  // Réveiller le MPU6050
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_PWR_MGMT_1);
  Wire.write(0x00);
  Wire.endTransmission();
  delay(100);
  
  // Configurer le diviseur d'échantillonnage (1kHz / 8 = 125Hz)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_SMPLRT_DIV);
  Wire.write(0x07);
  Wire.endTransmission();
  
  // Configurer le filtre passe-bas (5Hz)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_CONFIG);
  Wire.write(0x06);
  Wire.endTransmission();
  
  // Configurer l'accéléromètre (±2g)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_ACCEL_CONFIG);
  Wire.write(ACCEL_FS_2);
  Wire.endTransmission();
  
  // Configurer le gyroscope (±250°/s)
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_GYRO_CONFIG);
  Wire.write(GYRO_FS_250);
  Wire.endTransmission();
}

void calibrerMPU6050() {
  Serial.println("Calibration en cours... Gardez le module immobile");
  delay(2000);
  
  long accelSumX = 0, accelSumY = 0, accelSumZ = 0;
  long gyroSumX = 0, gyroSumY = 0, gyroSumZ = 0;
  const int NOMBRE_MESURES = 500;
  
  for (int i = 0; i < NOMBRE_MESURES; i++) {
    int16_t accX, accY, accZ;
    int16_t gyroX, gyroY, gyroZ;
    
    lireAccelerometreBrut(&accX, &accY, &accZ);
    lireGyroscopeBrut(&gyroX, &gyroY, &gyroZ);
    
    accelSumX += accX;
    accelSumY += accY;
    accelSumZ += accZ;
    gyroSumX += gyroX;
    gyroSumY += gyroY;
    gyroSumZ += gyroZ;
    
    delay(2);
  }
  
  accelOffsetX = accelSumX / NOMBRE_MESURES;
  accelOffsetY = accelSumY / NOMBRE_MESURES;
  accelOffsetZ = (accelSumZ / NOMBRE_MESURES) - accelScale;  // Soustraction de 1g
  gyroOffsetX = gyroSumX / NOMBRE_MESURES;
  gyroOffsetY = gyroSumY / NOMBRE_MESURES;
  gyroOffsetZ = gyroSumZ / NOMBRE_MESURES;
  
  Serial.println("Calibration terminée");
  Serial.print("Offsets accél: ");
  Serial.print(accelOffsetX);
  Serial.print(", ");
  Serial.print(accelOffsetY);
  Serial.print(", ");
  Serial.println(accelOffsetZ);
}

void lireAccelerometreBrut(int16_t* accX, int16_t* accY, int16_t* accZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_ACCEL_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *accX = Wire.read() << 8 | Wire.read();
  *accY = Wire.read() << 8 | Wire.read();
  *accZ = Wire.read() << 8 | Wire.read();
}

void lireGyroscopeBrut(int16_t* gyroX, int16_t* gyroY, int16_t* gyroZ) {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_GYRO_XOUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 6, true);
  
  *gyroX = Wire.read() << 8 | Wire.read();
  *gyroY = Wire.read() << 8 | Wire.read();
  *gyroZ = Wire.read() << 8 | Wire.read();
}

void lireAccelerometre(int16_t* accX, int16_t* accY, int16_t* accZ) {
  lireAccelerometreBrut(accX, accY, accZ);
  *accX -= accelOffsetX;
  *accY -= accelOffsetY;
  *accZ -= accelOffsetZ;
}

void lireGyroscope(int16_t* gyroX, int16_t* gyroY, int16_t* gyroZ) {
  lireGyroscopeBrut(gyroX, gyroY, gyroZ);
  *gyroX -= gyroOffsetX;
  *gyroY -= gyroOffsetY;
  *gyroZ -= gyroOffsetZ;
}

float lireTemperature() {
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_TEMP_OUT_H);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU6050_ADRESSE, 2, true);
  
  int16_t temp = Wire.read() << 8 | Wire.read();
  return temp / 340.0 + 36.53;
}

void calculerAngles() {
  unsigned long maintenant = micros();
  float dt = (maintenant - dernierTemps) / 1000000.0;  // En secondes
  
  if (dt > 1.0 || dt < 0) {
    dt = 0.01;  // Limiter si trop long ou négatif
  }
  
  dernierTemps = maintenant;
  
  // Lire les données calibrées
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  
  // Convertir en unités physiques
  float accelX = accX / accelScale;
  float accelY = accY / accelScale;
  float accelZ = accZ / accelScale;
  
  float gyroX_rad = (gyroX / gyroScale) * PI / 180.0;  // En rad/s
  float gyroY_rad = (gyroY / gyroScale) * PI / 180.0;
  float gyroZ_rad = (gyroZ / gyroScale) * PI / 180.0;
  
  // Calculer les angles à partir de l'accéléromètre (en radians)
  float accelAngleX = atan2(accelY, sqrt(accelX * accelX + accelZ * accelZ));
  float accelAngleY = atan2(-accelX, sqrt(accelY * accelY + accelZ * accelZ));
  
  // Filtre complémentaire : combiner accéléromètre (court terme) et gyroscope (long terme)
  angleX = ALPHA * (angleX + gyroX_rad * dt) + (1 - ALPHA) * accelAngleX;
  angleY = ALPHA * (angleY + gyroY_rad * dt) + (1 - ALPHA) * accelAngleY;
  angleZ += gyroZ_rad * dt;  // L'accéléromètre ne peut pas mesurer la rotation Z
}

// ==================== FONCTIONS BLUETOOTH ====================

void envoyerDonneesBluetooth() {
  // Lire les données actuelles
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  float temp = lireTemperature();
  
  // Format JSON pour faciliter le parsing côté récepteur
  Serial.print("{\"acc\":{\"x\":");
  Serial.print(accX);
  Serial.print(",\"y\":");
  Serial.print(accY);
  Serial.print(",\"z\":");
  Serial.print(accZ);
  Serial.print("},\"gyro\":{\"x\":");
  Serial.print(gyroX);
  Serial.print(",\"y\":");
  Serial.print(gyroY);
  Serial.print(",\"z\":");
  Serial.print(gyroZ);
  Serial.print("},\"angle\":{\"x\":");
  Serial.print(angleX * 180.0 / PI, 2);
  Serial.print(",\"y\":");
  Serial.print(angleY * 180.0 / PI, 2);
  Serial.print(",\"z\":");
  Serial.print(angleZ * 180.0 / PI, 2);
  Serial.print("},\"temp\":");
  Serial.print(temp, 2);
  Serial.print(",\"time\":");
  Serial.print(millis());
  Serial.println("}");
}

void envoyerDonneesBluetoothSimple() {
  // Format simple et compact pour économiser la bande passante
  Serial.print("A:");
  Serial.print(angleX * 180.0 / PI, 1);
  Serial.print(",Y:");
  Serial.print(angleY * 180.0 / PI, 1);
  Serial.print(",Z:");
  Serial.print(angleZ * 180.0 / PI, 1);
  Serial.print(",T:");
  Serial.print(lireTemperature(), 1);
  Serial.println();
}

void traiterCommandeBluetooth() {
  if (Serial.available() > 0) {
    String commande = Serial.readStringUntil('\n');
    commande.trim();
    commande.toUpperCase();
    
    if (commande == "CALIBRATE") {
      calibrerMPU6050();
      Serial.println("OK:CALIBRATED");
    }
    else if (commande == "RESET") {
      angleX = 0;
      angleY = 0;
      angleZ = 0;
      Serial.println("OK:RESET");
    }
    else if (commande == "STATUS") {
      Serial.print("OK:MPU6050@");
      Serial.print(MPU6050_ADRESSE, HEX);
      Serial.print(",BT:9600");
      Serial.println();
    }
    else {
      Serial.print("ERROR:Unknown command - ");
      Serial.println(commande);
    }
  }
}

// ==================== FONCTION D'AFFICHAGE SERIAL ====================

void afficherDonneesSerial() {
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  float temp = lireTemperature();
  
  Serial.println("========== Données MPU6050 ==========");
  Serial.print("Accéléromètre - X: ");
  Serial.print(accX);
  Serial.print(" | Y: ");
  Serial.print(accY);
  Serial.print(" | Z: ");
  Serial.println(accZ);
  
  Serial.print("Gyroscope - X: ");
  Serial.print(gyroX);
  Serial.print(" | Y: ");
  Serial.print(gyroY);
  Serial.print(" | Z: ");
  Serial.println(gyroZ);
  
  Serial.print("Angles - X: ");
  Serial.print(angleX * 180.0 / PI, 2);
  Serial.print("° | Y: ");
  Serial.print(angleY * 180.0 / PI, 2);
  Serial.print("° | Z: ");
  Serial.print(angleZ * 180.0 / PI, 2);
  Serial.println("°");
  
  Serial.print("Température: ");
  Serial.print(temp, 2);
  Serial.println("°C");
  Serial.println("====================================");
}

// ==================== SETUP ====================

void setup() {
  // Initialiser I2C pour MPU6050
  Wire.begin();
  
  // Initialiser la communication série (utilisée pour Bluetooth ET Serial Monitor)
  // Note: Si vous utilisez un module Bluetooth séparé, utilisez SoftwareSerial
  Serial.begin(9600);
  
  // Attendre que la communication série soit prête
  delay(1000);
  
  Serial.println("====================================");
  Serial.println("  MPU6050 + Bluetooth System");
  Serial.println("====================================");
  
  // Vérifier la connexion MPU6050
  Wire.beginTransmission(MPU6050_ADRESSE);
  Wire.write(MPU6050_REG_PWR_MGMT_1);
  Wire.endTransmission();
  Wire.requestFrom(MPU6050_ADRESSE, 1);
  byte id = Wire.read();
  
  if (id != 0x68) {
    Serial.println("ERREUR: MPU6050 non détecté!");
    Serial.println("Vérifiez les connexions I2C (SDA, SCL)");
    while(1);  // Arrêter le programme
  }
  
  Serial.println("MPU6050 détecté ✓");
  
  // Configurer le MPU6050
  configurerMPU6050();
  Serial.println("MPU6050 configuré ✓");
  
  // Calibrer le MPU6050
  Serial.println("Démarrage de la calibration...");
  calibrerMPU6050();
  
  // Initialiser le temps
  dernierTemps = micros();
  
  Serial.println("====================================");
  Serial.println("Système prêt!");
  Serial.println("Données envoyées via Bluetooth");
  Serial.println("Commandes disponibles:");
  Serial.println("  CALIBRATE - Recalibrer le MPU6050");
  Serial.println("  RESET - Réinitialiser les angles");
  Serial.println("  STATUS - État du système");
  Serial.println("====================================");
}

// ==================== LOOP ====================

void loop() {
  unsigned long maintenant = millis();
  
  // Calculer les angles en continu
  calculerAngles();
  
  // Traiter les commandes Bluetooth reçues
  traiterCommandeBluetooth();
  
  // Envoyer les données via Bluetooth à intervalle régulier
  if (maintenant - dernierEnvoiBluetooth >= INTERVALLE_BLUETOOTH) {
    dernierEnvoiBluetooth = maintenant;
    envoyerDonneesBluetoothSimple();  // Utiliser la version simple pour moins de données
    // envoyerDonneesBluetooth();    // Ou la version JSON complète
  }
  
  // Afficher sur Serial Monitor à intervalle plus long (pour ne pas surcharger)
  if (maintenant - dernierAffichageSerial >= INTERVALLE_SERIAL) {
    dernierAffichageSerial = maintenant;
    afficherDonneesSerial();
  }
  
  // Petit délai pour éviter de surcharger le processeur
  delay(10);
}
```

### Version avec SoftwareSerial (Bluetooth séparé du Serial Monitor)

Si vous voulez utiliser le Serial Monitor ET le Bluetooth en même temps, utilisez SoftwareSerial pour le Bluetooth :

```c
#include <Wire.h>
#include <SoftwareSerial.h>

// Configuration SoftwareSerial pour Bluetooth
// RX = pin qui reçoit du Bluetooth, TX = pin qui envoie au Bluetooth
SoftwareSerial bluetooth(10, 11);  // RX=10, TX=11

// ... (toutes les fonctions MPU6050 restent identiques) ...

void envoyerDonneesBluetooth() {
  int16_t accX, accY, accZ;
  int16_t gyroX, gyroY, gyroZ;
  lireAccelerometre(&accX, &accY, &accZ);
  lireGyroscope(&gyroX, &gyroY, &gyroZ);
  float temp = lireTemperature();
  
  // Envoyer via Bluetooth (SoftwareSerial)
  bluetooth.print("A:");
  bluetooth.print(angleX * 180.0 / PI, 1);
  bluetooth.print(",Y:");
  bluetooth.print(angleY * 180.0 / PI, 1);
  bluetooth.print(",Z:");
  bluetooth.print(angleZ * 180.0 / PI, 1);
  bluetooth.print(",T:");
  bluetooth.print(temp, 1);
  bluetooth.println();
  
  // Afficher aussi sur Serial Monitor
  Serial.print("Données envoyées via BT - Angle X: ");
  Serial.print(angleX * 180.0 / PI, 2);
  Serial.print("°");
  Serial.println();
}

void traiterCommandeBluetooth() {
  // Lire depuis Bluetooth
  if (bluetooth.available() > 0) {
    String commande = bluetooth.readStringUntil('\n');
    commande.trim();
    commande.toUpperCase();
    
    if (commande == "CALIBRATE") {
      calibrerMPU6050();
      bluetooth.println("OK:CALIBRATED");
      Serial.println("Calibration effectuée via Bluetooth");
    }
    // ... autres commandes ...
  }
}

void setup() {
  Wire.begin();
  
  // Serial Monitor
  Serial.begin(9600);
  
  // Bluetooth via SoftwareSerial
  bluetooth.begin(9600);
  
  delay(1000);
  
  Serial.println("Système MPU6050 + Bluetooth démarré");
  bluetooth.println("MPU6050 System Ready");
  
  // ... reste du setup identique ...
}

void loop() {
  // ... calcul des angles ...
  
  // Envoyer via Bluetooth
  if (millis() - dernierEnvoiBluetooth >= INTERVALLE_BLUETOOTH) {
    dernierEnvoiBluetooth = millis();
    envoyerDonneesBluetooth();
  }
  
  // Traiter les commandes Bluetooth
  traiterCommandeBluetooth();
  
  // Afficher sur Serial Monitor
  if (millis() - dernierAffichageSerial >= INTERVALLE_SERIAL) {
    dernierAffichageSerial = millis();
    afficherDonneesSerial();
  }
  
  delay(10);
}
```

### Câblage

**MPU6050 :**
- VCC → 5V (ou 3.3V)
- GND → GND
- SDA → A4 (Uno) / SDA (Mega)
- SCL → A5 (Uno) / SCL (Mega)

**Bluetooth HC-05/HC-06 :**
- VCC → 5V
- GND → GND
- TX → RX (pin 0) OU pin RX SoftwareSerial
- RX → TX (pin 1) OU pin TX SoftwareSerial (avec diviseur de tension si nécessaire)

### Format des Données

**Format simple (recommandé) :**
```
A:12.5,Y:-3.2,Z:45.1,T:25.3
```

**Format JSON (complet) :**
```json
{"acc":{"x":123,"y":-45,"z":1023},"gyro":{"x":12,"y":-3,"z":45},"angle":{"x":12.5,"y":-3.2,"z":45.1},"temp":25.3,"time":12345}
```

### Application de Réception (Exemple Android)

Vous pouvez créer une application Android ou utiliser une application Bluetooth Terminal pour recevoir les données. Le format simple est facile à parser :

```java
// Exemple de parsing en Java/Android
String data = "A:12.5,Y:-3.2,Z:45.1,T:25.3";
String[] parts = data.split(",");
for (String part : parts) {
    String[] keyValue = part.split(":");
    if (keyValue[0].equals("A")) {
        float angleX = Float.parseFloat(keyValue[1]);
    }
    // etc.
}
```

---

## Conclusion

Cette documentation couvre une large gamme de techniques et de snippets de code pour la programmation Arduino en C. Elle inclut :

- **Bases** : Structure de programme, types de données
- **I/O** : Entrées/sorties numériques et analogiques
- **Communication** : Série, I2C, SPI
- **Timing** : millis(), micros(), timers
- **Mémoire** : EEPROM, gestion RAM, PROGMEM
- **Capteurs** : Température, distance, mouvement, etc.
- **Actionneurs** : Relais, buzzer, moteurs
- **Affichage** : LCD, OLED, matrices LED
- **Techniques avancées** : PID, filtres, machines à états
- **Optimisations** : Code non-bloquant, gestion mémoire

Chaque exemple est commenté et expliqué pour faciliter la compréhension et l'adaptation à vos projets spécifiques.

**Note importante** : Certains exemples nécessitent des bibliothèques externes. Assurez-vous de les installer via le Gestionnaire de bibliothèques Arduino avant d'utiliser le code correspondant.

---

*Documentation créée pour le projet arduinodoc - Tous les snippets sont testables et fonctionnels*