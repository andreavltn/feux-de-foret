# Simulation des feux de forêt avec NetLogo
 
Simulation multi-agents d'un incendie de forêt, développée en NetLogo.

<p align="center">
 <img src="apercu1.png" alt="Aperçu1 de la simulation" width="45%">
 <img src="apercu2.png" alt="Aperçu2 de la simulation" width="45%">
</p>
 
## Présentation
 
### Contexte
 
Ce projet s'inscrit dans le cadre de la Programmation Agent. Nous étudions la dynamique d'un incendie de forêt et les interactions entre la propagation du feu et l'environnement, avec trois types d'agents : les pompiers, les gardes et les pyromanes.
 
La simulation se déroule dans le logiciel NetLogo, bien adapté à la modélisation de systèmes complexes impliquant un grand nombre d'agents et leurs interactions locales, avec une grande facilité pour faire varier les paramètres et tester différents scénarios.
 
### Objectifs
 
- **Modéliser les comportements :** implémentation de machines à états finis pour chaque type d'agent.
- **Simuler la dynamique :** reproduire les effets environnementaux (propagation du feu, repousse de la forêt, diffusion de l'odeur).
- **Analyser :** tester l'impact des paramètres et en déduire des solutions.
---
 
## Architecture des agents
 
### Description des agents
 
| Agent    | Rôle                                      | Attributs                                                                                                                                                                                   |
| -------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| patch    | Gérer l'état du terrain et les dynamiques | `est-foret?`, `est-terre?`, `est-base?`, `en-feu?`, `est-crame?`, `est-eteint?`, `en-pousse?`, `taille`, `cpt-repousse`, `cpt-reprise-pousse`, `odeur-pyro`, `durabilite-base`, `etat-base` |
| pompier  | Éteindre les feux                         | `eau-restante`, `etat`, `vitesse`, `a-eteindre`                                                                                                                                             |
| garde    | Traquer et capturer les pyromanes         | `etat`, `vitesse`                                                                                                                                                                           |
| pyromane | Déclencher des feux                       | `etat`, `vitesse`, `mon-garde`                                                                                                                                                              |
 
### Dynamiques et interactions des agents
 
- **Pompier :** sa dynamique est hiérarchique. La condition `eau-restante` ≤ 0 force l'état `en-ravitaillement`, et la condition `urgence-base?` force l'état `en-urgence` avant même de chercher des patches en feu.
  - **Règle de ravitaillement :** si ma réserve est vide, alors je me ravitaille.
  - **Règle de patrouille :** si ma réserve n'est pas vide, que la base ne brûle pas et que je ne vois pas de feu, alors je patrouille.
  - **Règle d'extinction :** si ma réserve n'est pas vide, que la base ne brûle pas et que je vois un feu, alors j'y vais et je l'éteins.
  - **Règle d'urgence :** si ma réserve n'est pas vide et que la base brûle, alors je passe en état d'urgence.
- **Garde :** sa dynamique repose sur la perception. Il traque un pyromane grâce à l'odeur que celui-ci dépose (`en-suivi-odeur`), puis se met en poursuite (`en-poursuite`) dès que sa cible entre dans son rayon de détection. Une fois la cible attrapée, l'arrestation devient prioritaire et il amène le pyromane capturé jusqu'à la base (`en-arrestation`).
  - **Règle d'arrestation :** si j'attrape un pyromane (en étant assez proche de lui), alors je l'amène à la base pour le capturer.
  - **Règle de patrouille :** si je n'arrête personne, que je ne poursuis personne et que je ne sens aucune odeur, alors je patrouille.
  - **Règle de suivi d'odeur :** si je n'arrête personne, que je ne poursuis personne et que je sens une odeur, alors je la suis.
  - **Règle de poursuite :** si je n'arrête personne et que je détecte un pyromane dans mon rayon de détection, alors je le poursuis.
- **Pyromane :** sa dynamique est axée sur la survie et la pyromanie : fuir (`en-fuite`) est prioritaire sur l'action par défaut (`en-pyromanie`). Une fois capturé (`en-capture`), il devient orange et suit le garde qui l'a attrapé (`mon-garde`).
  - **Règle de capture :** si je suis capturé, alors je suis mon garde, et si j'arrive à la base, alors je disparais.
  - **Règle de pyromanie :** si je ne suis pas capturé et que je ne vois pas de menace, alors je mets le feu.
  - **Règle de fuite :** si je ne suis pas capturé et que je détecte une menace, alors je fuis.
- **Patches :** les patches sont au centre de la simulation et la rendent vivante.
  - **Mise en place :** nous définissons d'abord les patches de la base (`est-base?`), où sont placés les gardes et les pompiers au `setup`. Le reste des patches est soit de la terre (`est-terre?`), soit de la forêt (`est-foret?`), ce qui donne un effet plus réaliste et ralentit la progression du feu.
  - **Forêt :** seuls les patches de forêt de taille maximale peuvent être enflammés par les pyromanes. La forêt se propage sur la terre voisine : le patch devient alors une forêt en pousse (`en-pousse?`) et sa taille augmente à chaque tick jusqu'à `taille-max`. Cela se voit par un dégradé de vert, du clair (taille 0) au foncé (taille max), tandis que la terre est marron.
  - **Feu sur la forêt :** un patch de forêt enflammé perd de la taille à chaque tick et sa couleur passe du rouge au rouge foncé, jusqu'à devenir cramé (`est-crame?`) à la taille 0. Après `temps-repousse-crame` ticks, il redevient une forêt de taille 0 qui repousse.
  - **Feu sur la base :** les patches de la base fonctionnent avec un système de durabilité (`durabilite-base-max`). Un patch de base enflammé perd de la durabilité à chaque tick et passe successivement par les états **indemne** (bleu), **endommagé** (violet), **critique** (rouge), puis **détruit** (noir) à 0 % de durabilité.
  - **Odeur :** les pyromanes déposent une odeur (`odeur-pyro`) qui se diffuse sur les patches voisins et s'évapore progressivement. Les gardes la suivent pour retrouver les pyromanes.
### Paramètres
 
Valeurs par défaut des curseurs et interrupteurs de l'interface :
 
| Paramètre                    | Rôle                                          | Défaut |
| ---------------------------- | --------------------------------------------- | ------ |
| `nombre-pompiers`            | Nombre de pompiers                            | 150    |
| `reserve-max-pompier`        | Réserve d'eau maximale d'un pompier           | 200    |
| `nombre-gardes`              | Nombre de gardes                              | 16     |
| `rayon-detection-gardes`     | Rayon de détection des gardes                 | 4      |
| `gardes-mort-feu`            | Les gardes meurent au contact du feu          | off    |
| `nombre-pyromanes`           | Nombre de pyromanes                           | 10     |
| `rayon-fuite-pyromanes`      | Distance à laquelle un pyromane fuit un garde | 4      |
| `chance-declencher-feu`      | Chance (%) de mettre le feu à un patch        | 2,5    |
| `pyromanes-mort-feu`         | Les pyromanes meurent au contact du feu       | off    |
| `taille-base`                | Taille de la base                             | 14     |
| `durabilite-base-max`        | Durabilité maximale d'un patch de base        | 100    |
| `pourcentage-foret`          | Pourcentage de forêt sur la carte             | 42     |
| `taille-max`                 | Taille maximale d'un patch de forêt           | 50     |
| `vitesse-propagation-foret`  | Chance (%) de propagation de la forêt         | 10     |
| `temps-repousse-crame`       | Temps de repousse d'un patch cramé (ticks)    | 6      |
| `vitesse-propagation-feu`    | Chance (%) de propagation du feu              | 10     |

![Aperçu de l'interface](interface.png)
 
---
 
## Analyses
 
### Scénarios
 
- **Scénario 1 : victoire des pyromanes (la base est détruite et tous les gardes sont morts).**
  Les pyromanes l'emportent s'il n'y a pas assez de pompiers et que tous les gardes meurent du feu. Pour cela, nous avons implémenté des interrupteurs (`gardes-mort-feu` et `pyromanes-mort-feu`) qui tuent les gardes (ou les pyromanes) lorsqu'ils se trouvent dans le feu. Activer `gardes-mort-feu` donne plus de chances aux pyromanes de l'emporter. Cette victoire est aussi facilitée :
  - en baissant le nombre de pompiers (`nombre-pompiers`), leur réserve d'eau (`reserve-max-pompier`) et la durabilité de la base (`durabilite-base-max`) ;
  - en augmentant la chance de mettre le feu à un patch (`chance-declencher-feu`) et la vitesse de propagation du feu (`vitesse-propagation-feu`).
- **Scénario 2 : victoire des pompiers et des gardes (tous les pyromanes sont capturés ou morts et il n'y a plus de feu).**
  Cette victoire passe par l'arrestation de tous les pyromanes. Les chances augmentent avec le nombre de gardes et leur rayon de détection (`rayon-detection-gardes`), en rendant les gardes insensibles au feu (`gardes-mort-feu` désactivé) et les pyromanes sensibles au feu (`pyromanes-mort-feu` activé). Elle est surtout favorisée par :
  - un nombre de pompiers et une réserve d'eau élevés, ainsi qu'une base plus grande avec une forte durabilité ;
  - un nombre de pyromanes bas, avec une faible chance de mettre le feu et une faible vitesse de propagation. Rendre les pyromanes sensibles au feu évite aussi d'avoir à tous les arrêter, puisqu'ils peuvent mourir encerclés par les flammes.
- **Scénario 3 : équilibre (les pompiers éteignent le feu progressivement pendant que les pyromanes continuent d'en déclencher, et la base est protégée).**
  Nous obtenons ce résultat en mettant le nombre de gardes à 0 et les autres paramètres à des valeurs élevées. Les pyromanes restent alors indéfiniment actifs et les pompiers continuent d'éteindre les feux. Par expérimentation, nous avons trouvé qu'un ratio de 1 pyromane pour 10 pompiers permet d'atteindre cet équilibre. C'est pourquoi les maxima des curseurs sont de 200 pompiers et de 20 pyromanes.
 
### Graphiques et moniteurs de l'interface
 
Nous avons ajouté des graphiques et des moniteurs pour suivre l'évolution de la simulation et l'impact des agents :
 
- le graphique « Efficacité des pompiers » montre le nombre de patches éteints à chaque tick ;
- le graphique « Gardes vs Pyromanes » montre l'incidence des gardes sur les pyromanes : on suit l'activité des pyromanes en fonction de la pression des gardes, puisqu'un pyromane qui fuit ne met pas le feu.
---
 
## Contenu du dépôt
 
- `incendie.nlogox` : le modèle NetLogo.
- `presentation.odp` : la présentation du projet.
- `README.md` : ce document.
## Processus d'utilisation
 
Pour exécuter et utiliser cette simulation :
 
1. **Prérequis :** téléchargez et installez [NetLogo](https://ccl.northwestern.edu/netlogo/) (**version 7.x** : le modèle est enregistré au format NetLogo 7).
2. **Récupération du projet :** téléchargez le fichier `incendie.nlogox` depuis l'onglet [Releases](https://github.com/andreavltn/feux-de-foret/releases/tag/final).
3. **Lancement :** ouvrez NetLogo, puis chargez le modèle via le menu *File > Open*.
4. **Configuration :** ajustez les curseurs (*sliders*) et les interrupteurs (*switches*) selon le scénario à tester (par exemple `nombre-pompiers`, `nombre-gardes`, `nombre-pyromanes`, `chance-declencher-feu`).
5. **Exécution :**
   - cliquez sur **setup** pour initialiser l'environnement et placer les agents ;
   - cliquez sur **go** pour lancer la simulation et observez les graphiques, les compteurs et les comportements sur la grille.
 
