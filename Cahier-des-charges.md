## Contexte

Le but du projet, dans le cours de développement informatique orienté application, consiste à créer un programme via le langage informatique Java. Dans le cas présent, le projet sera un jeu d’échec.

## Objectif

Coder un jeu d’échec pouvant être manipuler via l'interface graphique et via l'interface console.

## Besoin

Pour notre projet, nous aurons besoin d'un Environnement de Développement Interactif (IDE). Celui utilisé sera Ecplise( car celui utilisé en cours)
Il nous permettra de rédiger et tester notre code, d'y ajouter une interface console et graphique.

## Exigence

Contrôler l’événementiel du jeu (début, actions mettant fin a une partie, déplacements interdits).
Limiter les déplacement dans l'espace.
Eviter "l'auto-élimination" (manger une de ses pièces).

## Initialisation du programme

Création de l'échiquier et des pièces. 
Chaque pièce est identifiée par sa position et son Id
Vérifications de la validité des déplacements

## Sources

Nous nous sommes beaucoup documenté de nombreux sites Internet pour trouver des astuces et des explications à des méthodes qui ne fonctionnaient pas et d'autres que le programme Eclipse nous proposait.
Les sites principaux sont : 
 - OpenClassroom
 - Stackoverflow
 - YouTube

## Déroulement

Nous avons respecté l'architecture mvc comme demandé
Nous avons utilisé les librairies java.AWT.Graphics pour construire un échiquier

##MVC
package jeu_echec
###Modèle 
Les classes utilisé sont celles créées au par avant (portant le nom des pièces).
Ces classes comportent la définition des pièces, ainsi que que leur fonction de déplacement

###Vue
Nous y avons crée la fenêtre de jeu, dans laquelle se trouve le bouton d'initialisation (qui va lancer la partie)
Nous avons placer les pièces sur l echiquier, malheureusement une erreur type 

###Controler
Nous y avons crée la méthode d'initialisation du jeu
Cette méthode crée la fenetre de jeu, contenant le bouton Start

