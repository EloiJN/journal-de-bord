# Memento FIGMA
## Les grilles et les cadres
### Différences entre cadre et un rectangle
Même si visuellement ils sont parfaitement identiques leur fonctionnement est différent. 
* Un cadre (frame) est un conteneur capable d'organiser et de contrôler les objets qu'il contient.
* Un rectangle est un objet graphique.
### Quand utiliser l'un ou l'autre ?
* Le rectangle
    - Un élément décoratif
    - Une forme géométrique
    - Un emplacement réservé à une image
* Le cadre (frame)
    - Un bouton
    - Une carte (card)
    - Une barre de navigation
    - Un formulaire
### Les frame écran
Dans figma les écrans sont représentés par des frames et ils sont définis par leur largeur (width) et par leur hauteur (Height), exmrimée en pixels.
Pour créer un écran, suivre les étapes suivantes :
- Cliquer sur F pour dessiner une frame (deuxième icone de la toolbar)
- Tracer un cadre approximativement aux dimensions souhaitées
- Selectionner le cadre que l'on viens de créer
- Rechercher la section **Layout** dans le panneau de propriétés
- Dans cette section, modifier les paramètres **W** (largeur) et H (hauteur) pour obtenir les dimensions souhaitées de l'écran.
### Les Layout guides (grille de mise en page)
Dans figma, les grid layout sont des repères visuels permettant de structurer une interface, d'aligner ses élément et de maintenir une cohérence dan sleur disposition.
Figma propose trois types de grilles :
- **Grid** : grille uniforme compos de carrés
- **Columns** : grille composée de colonnes verticales
- **Rows** : grillec omposée de ligne horizontales
Pour ajouter une grille de mise en page, suivre les étapes suivantes :
* Sélectionner la frame sur laquelle appliquer la grille
* Rechercher la section **Layout guide** dans le panneau des propriétés
* Cliquer sur l'îcone + pour ajouter une grille
* Sélectionner le type de grille souhaité
* Configurer les paramètres en fonction des besoins de l'interface
Dans le cas d'une grille de colonnes de type **Stretch**, les principaux paramètres sont :
* **Count** : nombre de colonnes
* **Types** : mode de dimensionnement des colonnes
* **Margin** : Espacement entre les bords du cadre et de la grille
* **Glutter** : espace entre les colonnes 
Les Layout grid sont des aides à la conception. Elles ne constitient pas des éléments graphiques visibles dans le rendu final de la maquette.