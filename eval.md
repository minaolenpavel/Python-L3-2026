# Modalités d'examen - Programmation L3 TAL

Le cours sera évalué à 60% sur le projet final, et à 40% sur le contrôle continu, soit les exercices du MOOC de l'Université d'Helsinki.

## Le contrôle continu

Le site de l'Université d'Helsinki évalue automatiquement les soumissions, chaque exercice est soit validé, soit non-validé (donc non rendu officiellement). Certains exercices peuvent contenir plusieurs parties, même si toutes les parties de l'exercice ne sont pas rendues, un exercice peut être partiellement validé.

Vous êtes évalués sur les parties 4 à 7. Et devez à minima compléter 25% d'une partie pour obtenir des points du contrôle continu. Plus vous compléter de parties, plus vous obtenez de points.

Pour chaque partie, vos points sont calculés à partir de ce barème ci-dessous.

|Progression dans la partie|Points obtenus|
|--------------------------|--------------|
|<25%|0pt|
|25%|0,5pt|
|50%|1pt|
|75%|1,5pt|
|100%|2pts|

> À titre d'exemple, un étudiant qui complète une partie à 100%, deux parties à 75% et une partie à 50% obtient la note de 6/8 ($2 + 1.5 \times 2 + 1$).

### Rendu

L'avancée du MOOC est à rendre sous forme de capture d'écran du tableau de progression avec votre nom apparent. **Date limite de rendu : 15/01/2027 à 12h**. Capture d'écran à envoyer par mail.

![Exemple de rendu avec le nom apparent au dessus de l'image et la progression sur les parties concernées](./img/screenshot.png).

## Le projet

### Présentation

Vous devrez concevoir et développer un programme Python permettant d'analyser un corpus textuel.

L'objectif est de développer un outil capable de prendre en entrée un fichier `.txt`, d'en extraire différentes informations linguistiques et statistiques, puis de présenter et d'exporter les résultats de l'analyse.

Vous devrez choisir un ouvrage sur le site [Project Gutenberg](https://www.gutenberg.org/), qui constituera votre corpus de référence pour développer et tester votre programme.

Attention : votre programme ne doit pas être conçu spécifiquement pour cet ouvrage. Il devra pouvoir fonctionner avec n'importe quel fichier texte au format .txt, indépendamment de son contenu.

### Cahier des charges

Les fonctionnalités suivantes constituent les objectifs de base du projet. Vous êtes libres de les approfondir et de proposer des fonctionnalités complémentaires afin d'enrichir votre outil.

#### Lecture et traitement du corpus

Le programme devra :

- Permettre de charger un fichier texte au format `.txt`.
- Lire et traiter le contenu du fichier.
- Prendre en charge les caractères accentués et les caractères Unicode.
- Fonctionner avec différents textes, et pas uniquement avec le corpus choisi sur Project Gutenberg.

Vous pourrez notamment réfléchir à la manière dont les textes sont découpés et traités : gestion de la ponctuation, des majuscules, des apostrophes, des tirets, etc.

#### Analyse statistique

Le programme devra extraire plusieurs statistiques permettant de caractériser le corpus.

Les statistiques minimales attendues sont :

- Nombre total de caractères
- Nombre total de mots
- Nombre total de phrases
- Nombre total de paragraphes
- Longueur moyenne des mots
- Nombre de mots différents (vocabulaire distinct)
- Liste des mots les plus fréquents, avec leur fréquence

Vous pourrez enrichir ces analyses avec d'autres indicateurs linguistiques ou statistiques pertinents.

Vous devrez préciser dans votre fichier README.md la méthode utilisée pour segmenter le texte en phrases, ainsi que les conventions retenues pour cette opération.

Par exemple :

- Affichage des K mots les plus fréquents, avec possibilité de choisir K
- Identification des mots les plus longs ou les plus courts
- Identification des mots n'apparaissant une seule fois
- Calcul de la richesse lexicale
- Distribution des longueurs de mots
- Comparaison des fréquences entre plusieurs textes
- Recherche d'un mot et affichage de ses occurrences

Ces exemples sont indicatifs. Vous êtes libres de proposer vos propres analyses.

#### Présentation des résultats

Les résultats devront être présentés directement dans le terminal.

Vous devrez porter une attention particulière à la lisibilité, à l'organisation des informations et à la facilité d'utilisation de votre programme.

Vous pouvez notamment utiliser :

- Des titres et des séparateurs pour structurer l'affichage
- Des tableaux et des colonnes alignées
- Des menus permettant de naviguer dans les différentes fonctionnalités
- Des couleurs pour distinguer les informations
- Des représentations graphiques simples à l'aide de caractères
- Des messages explicites pour guider l'utilisateur

#### Exportation des résultats

Votre programme devra permettre d'exporter les statistiques calculées dans un fichier structuré au format :

- JSON (`.json`)
- ou XML (`.xml`)

Le fichier exporté devra contenir les statistiques produites par le programme, dans une structure cohérente et exploitable par un autre logiciel.

Vous pouvez également proposer les deux formats, ou permettre à l'utilisateur de sélectionner les informations qu'il souhaite exporter.

### Contraintes techniques

- Le projet doit être développé en Python
- L'installation de bibliothèques externes n'est pas nécessaire et les bibliothèques tierces ne sont pas attendues
- Votre programme doit être organisé en plusieurs fonctions et/ou modules, chacune ayant un rôle identifiable
- Vous devez veiller à la lisibilité et à la maintenabilité de votre code
- Les annotations de types (*type hints*) sont encouragées
- Les commentaires et docstrings doivent faciliter la compréhension du programme lorsqu'ils sont nécessaires

Vous êtes libres dans vos choix d'organisation et de conception, tant que votre programme respecte les exigences du projet.

### Rendu

Vous devrez fournir :

1. Le code source complet de votre programme Python.
2. Le fichier texte (`.txt`) de l'ouvrage choisi sur Project Gutenberg, ou les informations permettant de retrouver précisément le corpus.
3. Un fichier README présentant le fonctionnement du programme et les instructions pour l'exécuter.
4. Un exemple de fichier d'exportation JSON ou XML généré par votre programme.

Votre programme devra pouvoir être exécuté et testé sans manipulation particulière, à partir des instructions fournies dans le README.

Le devoir est à rendre par mail avant **le 15/01/2027 à 12h**.

### Modalités d'évaluation

Le projet représente **60 % de la note finale**, soit 12 points sur 20.

L'évaluation reposera sur les quatre critères suivants :

| Critère | Points |
|---|---:|
| Fonctionnalités et richesse de l'outil | 5 pts |
| Interface et expérience utilisateur | 1,5 pts |
| Qualité et maintenabilité du code | 3 pts |
| Robustesse et gestion des erreurs | 2 pts |
| **Total** | **12 pts** |

#### Détail des critères d'évaluation

##### Fonctionnalités et richesse de l'outil – 5 points

- Respect des fonctionnalités minimales du cahier des charges : 3 pts.
- Enrichissement des fonctionnalités, ajout de possibilités pertinentes et prise d'initiative : 2 pts.

L'évaluation prendra en compte la pertinence des ajouts, leur qualité d'implémentation et leur intégration dans le programme.

##### Interface et expérience utilisateur – 1,5 point

- Lisibilité et organisation des informations affichées : 0,5 pt.
- Ergonomie et facilité d'utilisation : 0,5 pt.
- Soin esthétique et présentation générale : 0,5 pt.

Une interface en terminal sera évaluée selon les mêmes exigences qu'une interface graphique : la qualité de présentation et l'expérience utilisateur priment sur la technologie utilisée.

##### Qualité et maintenabilité du code – 3 points

- Organisation du programme en fonctions cohérentes : 1 pt.
- Lisibilité du code et pertinence des noms de variables et fonctions : 0,75 pt.
- Utilisation pertinente des annotations de types (*type hints*) : 0,5 pt.
- Commentaires et docstrings lorsqu'ils sont utiles : 0,25 pt.
- Absence de répétitions inutiles et bonne organisation générale : 0,5 pt.

##### Robustesse et gestion des erreurs – 2 points

- Gestion des erreurs de lecture de fichiers (fichier inexistant, inaccessible, etc.) : 0,75 pt.
- Gestion des entrées utilisateur incorrectes : 0,5 pt.
- Fonctionnement avec des textes de contenus et de tailles différents : 0,5 pt.
- Gestion des erreurs lors de l'exportation : 0,25 pt.

### Conseils et recommandations

Le cahier des charges définit les objectifs de base du projet, mais ne limite pas les possibilités de développement.

Vous êtes encouragés à réfléchir aux besoins d'un utilisateur qui souhaiterait réellement se servir de votre programme : quelles options pourrait-il vouloir configurer ? Quelles informations supplémentaires pourraient lui être utiles ? Comment rendre l'analyse plus flexible et les résultats plus faciles à exploiter ?

La pertinence des fonctionnalités proposées, le soin apporté à leur réalisation et la cohérence générale de l'outil seront particulièrement appréciés.

L'objectif est de concevoir un véritable outil d'analyse textuelle : fonctionnel, agréable à utiliser, pertinent dans ses analyses et suffisamment bien structuré pour pouvoir être repris et amélioré par quelqu'un d'autre.

**En somme, vous ne devez pas faire cet outil comme si c'était un devoir, mais comme si c'était réellement une mission que vous avez reçu**.
