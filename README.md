# Projet POO : Jeu de la vie de Conway

## Description générale

Ce projet est une implémentation en C++ du Jeu de la vie de Conway sous la forme d’un automate cellulaire.  
Il s’inscrit dans le cadre d’un projet de Programmation Orientée Objet (POO) et a pour objectifs :

- de modéliser un système simple (une population de cellules) en objets cohérents ;
- de mettre en œuvre les grands principes de la POO (encapsulation, interfaces, polymorphisme…) ;
- de respecter autant que possible les principes SOLID ;
- de bien séparer la logique métier (règles du jeu) de la partie interface (console et graphique) ;
- d’utiliser la bibliothèque SFML pour l’interface graphique.

L’application permet de simuler l’évolution d’une grille de cellules, soit en mode console, soit en mode graphique.

---
## Fonctionnalités

### Modèle de grille

- Grille rectangulaire 2D de dimensions `largeur × hauteur`.
- Chaque cellule est dans l’un des états suivants :
  - morte (`0`) ;
  - vivante (`1`) ;
  - obstacle (`2`) : cellule spéciale dont l’état ne change jamais.
- Voisinage **torique** :
  - les bords gauche/droite et haut/bas sont adjacents ;
  - une cellule du bord « voit » ses voisines en rebouclant de l’autre côté de la grille.

### Règles du Jeu de la vie

À chaque itération, l’état de la grille est mis à jour selon les règles classiques :

- Une cellule morte possédant **exactement trois** voisines vivantes devient vivante.
- Une cellule vivante possédant **deux ou trois** voisines vivantes reste vivante.
- Dans tous les autres cas, la cellule meurt ou reste morte.
- Une cellule marquée **obstacle** ne change jamais d’état.

#### 1. Mode console (CLI)

- La grille est affichée dans le terminal à chaque itération.

Représentation textuelle :

- `#` : cellule vivante ;
- `.` : cellule morte ;
- `X` : cellule obstacle.

Les itérations s’enchaînent avec un **délai configurable** entre deux générations.

#### 2. Mode graphique (SFML)

- Une fenêtre SFML affiche la grille de cellules.
- Chaque cellule est dessinée sous forme de carré :
  - couleur différente pour vivant, mort et obstacle ;
  - dessin d’une grille (lignes) pour mieux visualiser les cases.
- La simulation s’exécute automatiquement, avec un **délai configurable** entre deux itérations.
- Fermeture de la fenêtre possible via la croix de la fenêtre.

### Population initiale

Deux stratégies de remplissage de la grille sont disponibles :

- **FilePopulator** :
  - initialise la grille à partir d’un fichier texte ;
  - le fichier décrit la taille et l’état initial de chaque cellule.
- **RandomPopulator** :
  - initialise la grille de manière aléatoire (cellules vivantes/mortes tirées au hasard).

Si aucun fichier n’est fourni, la population initiale est générée **aléatoirement**.

### Gestion de l’évolution

À chaque itération :

- la grille calcule le nouvel état de toutes les cellules ;
- la vue (CLI ou SFML) est mise à jour ;
- un délai (`deltaMs`) est appliqué.

Un **nombre maximal d’itérations** peut être fourni en paramètre.

La simulation s’arrête lorsque :

- le nombre maximal d’itérations est atteint, **ou**
- la grille n’évolue plus (état stable).

### Fichiers d’exemples

Des fichiers de motifs préconfigurés sont fournis, par exemple :

- `glider.txt` : motif planeur (glider) ;
- `gun.txt` : motif de type glider gun.

Ils sont compatibles avec le format de fichier décrit ci-dessous.

---

## Architecture logicielle (POO & SOLID)

Le projet est structuré en plusieurs classes et interfaces, avec une séparation claire des responsabilités.

### Modèle de données

#### `Cell`

Représente une cellule individuelle.

**Attributs :**

- `alive` : booléen indiquant si la cellule est vivante ;
- `obstacle` : booléen indiquant si la cellule est un obstacle.

**Méthodes principales :**

- `setState(bool)` : modifie l’état vivant/mort (sans effet si c’est un obstacle) ;
- `setObstacle(bool)` : marque la cellule comme obstacle ;
- `isAlive() const` : indique si la cellule est vivante ;
- `isObstacle() const` : indique si la cellule est un obstacle.

#### `Grid`

Représente l’ensemble de la grille de cellules.

- Contient une structure de type `std::vector<std::vector<Cell>>`.

**Responsabilités :**

- initialisation de la grille (toutes cellules mortes) ;
- accès et modification de l’état d’une cellule (`setCellState`, `setCellObstacle`) ;
- interrogation de l’état (`isCellAlive`, `isCellObstacle`) ;
- calcul du nombre de voisines vivantes avec rebouclage torique ;
- application des règles du Jeu de la vie sur l’ensemble de la grille :
  - construction d’un nouvel état ;
  - indicateur de changement (`bool update()` renvoie `true` si au moins une cellule a changé).

### Logique de simulation

#### `Game`

Coordonne la boucle principale de simulation.

**Dépend :**

- d’une `Grid` (modèle) ;
- d’un `IRenderer` (vue).

**Responsabilités :**

- exécuter la boucle de simulation :
  - récupération des événements via le renderer ;
  - mise à jour de la grille ;
  - rendu de la grille ;
  - temporisation entre itérations ;
- arrêter la boucle si :
  - le renderer n’est plus ouvert (fenêtre fermée) ;
  - le nombre d’itérations maximum est atteint ;
  - la grille n’a plus changé entre deux itérations.

### Interfaces de rendu

#### `IRenderer`

Interface définissant le contrat pour tous les moteurs de rendu.

**Méthodes typiques :**

- `bool isOpen() const` ;
- `void pollEvents()` ;
- `void render(const Grid&)` ;
- `void sleep(int ms)`.

#### `CLIRenderer`

Implémentation console de `IRenderer`.

- Affiche la grille dans le terminal en ASCII (`#`, `.`, `X`).
- Ne gère pas d’événements complexes (la simulation tourne jusqu’à la condition d’arrêt).

#### `SFMLRenderer`

Implémentation graphique de `IRenderer` en s’appuyant sur SFML.

- Ouvre une fenêtre, dessine :
  - les cellules (couleurs différentes pour chaque type) ;
  - un quadrillage pour visualiser la structure de la grille.
- Gère l’événement de fermeture de fenêtre.

### Interfaces de population

#### `IPopulator`

Interface décrivant une stratégie d’initialisation de grille.

**Méthode principale :**

- `int populate(Grid&)`.

#### `FilePopulator`

Implémente `IPopulator`.

- Lit un fichier texte ;
- interprète la première ligne comme dimensions ;
- interprète chaque valeur comme état de cellule (`0`/`1`/`2`).

#### `RandomPopulator`

Implémente `IPopulator`.

- Remplit la grille avec des cellules vivantes ou mortes tirées aléatoirement.

---

## Tests unitaires

### `Unit::tests()`

Regroupe plusieurs tests unitaires exécutés automatiquement au lancement du programme.

- Crée une petite grille, applique différentes configurations de voisines et vérifie que :
  - une cellule meurt par **sous-population** ;
  - une cellule survit avec **2–3** voisines ;
  - une cellule naît avec **exactement 3** voisines ;
  - une cellule meurt par **surpopulation**.
- Affiche un score de type `Tests : X / 4` dans la console avant de démarrer la simulation.
- En cas d’échec d’un test, le score reflète le nombre de règles correctement vérifiées.
- Les tests constituent une première base et peuvent être complétés par d’autres scénarios (motifs plus complexes, obstacles, etc.).

Cette organisation illustre une approche orientée objet, avec une séparation nette entre modèle, logique de contrôle et vue, et l’utilisation d’interfaces (`IRenderer`, `IPopulator`) pour favoriser l’extension et le respect du principe d’ouverture/fermeture (OCP).

---

## Prérequis et installation

### Environnement

- Système d’exploitation : **Linux** (par exemple Ubuntu).
- Compilateur C++ : compatible **C++11** ou supérieur (par exemple `clang++` ou `g++`).
- Bibliothèques :
  - **SFML** (modules `graphics`, `window`, `system`, `audio`, `network` si nécessaire).

### Installation de SFML (exemple Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install libsfml-dev
```

---

## Récupération du projet

Cloner ou copier le dépôt contenant les fichiers `*.cpp`, `*.hpp`, le `Makefile.txt`, ainsi que les fichiers d’exemple (`glider.txt`, `gun.txt`, etc.).

### Compilation et exécution

#### Compilation

Depuis la racine du projet :

```bash
make
```

Cela génère un exécutable nommé :

```bash
./main
```

Pour une version de debug (optimisations désactivées) :

```bash
make main-debug
```

Pour nettoyer les exécutables :

```bash
make clean
```

#### Lancement de la simulation

La signature générale du programme est :

```bash
./main <renderer: cli|sfml> [fichier_grille] [maxIterations] [deltaMs]
```

* `<renderer>` :
    * `cli` : mode console ;
    * `sfml` : mode graphique SFML.
* `[fichier_grille]` (optionnel) :
    * chemin vers un fichier texte décrivant l’état initial de la grille ;
    * si omis, la grille est initialisée aléatoirement.
* `[maxIterations]` (optionnel) :
    * nombre maximal d’itérations ;
    * valeur négative ou absence de paramètre → nombre illimité (jusqu’à état stable).
* `[deltaMs]` (optionnel) :
    * délai en millisecondes entre deux itérations (par défaut : 100 ms).

#### Exemples

Lancer en mode console avec une grille aléatoire :

```bash
./main cli
```

Lancer en mode console avec un motif préconfiguré (ex. planeur) pendant 200 itérations, 100 ms entre chaque :

```bash
./main cli glider.txt 200 100
```

Lancer en mode graphique avec un glider gun :

```bash
./main sfml gun.txt
```

Le Makefile propose également une cible de lancement rapide (exemple) :

```bash
make run
```

qui exécute typiquement :

```bash
./main sfml gun.txt
```

## Format des fichiers d’entrée

Les fichiers de configuration de grille sont des fichiers texte structurés comme suit :

* Première ligne : deux entiers `W H` (largeur, hauteur) ;
* Ensuite : `H` lignes contenant chacune `W` entiers séparés par des espaces.

Par convention :

* `0` : cellule morte ;
* `1` : cellule vivante ;
* `2` : cellule obstacle.

### Exemple simple

```
5 10
0 0 1 0 0 0 0 0 0 0
0 0 0 1 0 0 0 0 0 0
0 1 1 1 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
```

### Exemples fournis

* `glider.txt` : configuration de planeur ;
* `gun.txt` : configuration de type glider gun.

Ces fichiers suivent le format ci-dessus et peuvent être passés directement au programme en argument.

## Tests unitaires

Les tests unitaires sont définis dans le module `Tests` et exécutés automatiquement au démarrage du programme :

* Ils vérifient le bon fonctionnement des règles de transition du Jeu de la vie sur des cas simples.
* Un score de type `Tests : X / 4` est affiché dans la console.
* En cas d’échec d’un test, le score reflète le nombre de règles correctement vérifiées.
* Les tests constituent une première base et peuvent être complétés par d’autres scénarios (motifs plus complexes, obstacles, etc.).

## Limitations et pistes d’amélioration

Quelques pistes d’extension possibles :

### Export des états

* écrire automatiquement les états successifs de la grille dans des fichiers (par exemple un dossier `<nom_fichier_entree>_out`), pour analyse a posteriori ;

### Contrôles interactifs

* permettre la pause/reprise de la simulation depuis la fenêtre SFML ;
* ajouter des raccourcis clavier pour modifier la vitesse (`deltaMs`) à la volée ;

### Édition de la grille

* ajout de cellules vivantes/obstacles au clic en mode graphique ;

### Motifs pré-programmés

* placement direct de constructions (gliders, oscillateurs…) pendant l’exécution, via le clavier ;

### Parallélisation

* paralléliser le calcul de la nouvelle génération (par exemple par lignes ou blocs) ;

### Amélioration de la robustesse

* gestion plus avancée des erreurs de fichier (fichier mal formé, dimensions incohérentes, etc.) ;
* validation stricte des paramètres de la ligne de commande.

Ces extensions permettraient de se rapprocher encore davantage des spécifications complètes du sujet et d’illustrer d’autres aspects de l’ingénierie logicielle (performances, ergonomie, robustesse).

## Auteurs

* Prénom NOM — Étudiant 1
* Prénom NOM — Étudiant 2

(À compléter en fonction du binôme réel.)
