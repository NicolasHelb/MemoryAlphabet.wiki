Fonctionnalités :
Chaque jeu devra proposer un système de score. Le jeu sera utilisable par
plusieurs utilisateurs ayant chacun un nom unique.
Les scores devront être conservés même après fermeture de l’application.
Enfin, chaque jeu devra disposer d’un menu (et possiblement sous menus)
permettant de :
- Démarrer une partie.
- Visualiser les scores des utilisateurs.
- Modifier quelques paramètres du jeu. Par exemple, pour un Pong, on
pourrait changer la vitesse initiale de la balle ou la taille initiale des raquettes,
la couleur du background, etc…
- Quitter l’application.
Additionnement, votre jeu devra également présenter un système de sauvegarde
permettant de mettre le jeu en pause, sauvegarder l’état du jeu, reprendre le jeu là
où il avait été arrêté après redémarrage de votre application.
Contraintes de développement :
- Votre jeu devra utiliser la bibliothèque d'interfaces utilisateur JavaFX.
- Votre jeu devra être compilable et exécutable dans un environnement Linux
Ubuntu tel qu’une des machines virtuelles utilisées en cours et déjà
disponible sur le SharePoint d’eCampus. Un script bash nommé « run.sh »
devra permettre la compilation et l’exécution de l’application en utilisant
seulement la commande suivante «bash run.sh » en terminale.
- Votre jeu devra utiliser des objets de la classe Position qui sera un classe
conteneur générique (template).
De manière générale, l’application devra faire un usage suffisant et correcte des
concepts vus au cours.
Les contraintes et fonctionnalités du projet sont susceptibles d’évoluer au cours du
temps. Pensez donc à adapter une stratégie de développement agile.
Note : certains points de la description ne sont pas précisés ou sont laissés
volontairement vagues. Il revient à vous de faire certains choix d’interprétations.
Veillez toutefois à ce que votre approche soit logique et justifiée. 
Rapport :
Il vous est demandé de rédiger un rapport décrivant la structure votre
implémentation. Votre rapport devra contenir au minimum les sections suivantes :
- Introduction
- Fonctionnalités
- Persistance des données
- Analyse
- Application des Design Patterns
- Conclusion
Introduction : Cette section devra introduire votre projet. Décrire ce qui a été
réaliser et présenter brièvement la structure de votre rapport.
Fonctionnalités : Cette section devra expliquer les fonctionnalités offertes
par votre application.
Persistance des données : Expliquez dans cette partie comment a été
gérée la persistance des données.
Analyse : Cette partie vous sera précisée ultérieurement. Considérez pour
l’instant au minimum les use cases et diagrammes de classes.
Application des Design Patterns : Vous devrez dans cette section décrire
les patterns utilisés et expliquer comment et pourquoi vous les avez utilisés.
Les diagrammes de la partie analyse pourront vous aider à illustrer vos
propos dans cette partie.
Conclusion : Votre conclusion sur le projet. Ce que vous avez réussi à faire
ou non durant le projet et les apprentissages que vous en tirez.
Respect des consignes :
Le non-respect des consignes énoncées dans ce document entrainera
automatiquement, sans possibilité de recours, une pénalité au niveau des points
pour le projet.
Défense Orale :
A la suite de la remise du projet, une défense orale sera organisée. Celle-ci aura
pour base le projet et servira à évaluer votre bonne maitrise des concepts vu
au cours (les designs patterns, les notions comme le couplage, etc…). Plus
d’informations sur cette défense sont déjà disponibles sur eCampus. 
Deadline et remise :
La deadline pour la remise du projet est le 16 Aout 2020 23h59. La remise se fera
sur eCampus. La remise se fera sous forme d’un .zip unique contenant votre code
ainsi que votre rapport au format .pdf . Toute remise d’un rapport dans un autre
format sera ignorée.
La remise d’une archive .rar (même à l’intérieur d’un .zip) entrainera
directement une pénalité pour le projet.
FAQ :
- Puis je ajouter d’autres sections ou sous-sections dans le rapport ?
Oui. La partie rapport de ce document donne seulement la structure minimum.
- Puis je coder ou rendre mon rapport en anglais ?
Oui. Pour ce qui est du code vous devez toutefois respecter les usages corrects
des conventions de nommage. Codez en anglais ou en français, pas les deux.
L’anglais étant recommandé.
- Puis je programmer sur Windows avec Eclipse ?
Oui vous pouvez programmer comme vous le désirez mais vous devez respecter
les contraintes de ce document, notamment : votre code doit être exécutable sur
un environnement linux Ubuntu via un script run.sh que vous devez fournir en
même temps que vos sources (voir les contraintes de développement). Une
machine préconfigurée avec le programme Pong est déjà disponible pour vous sur
le SharePoint.
- Puis je utiliser un outil comme Scene Builder pour la création
d’interfaces graphique ?
Oui tant que le code généré fasse partie de la bibliothèque d'interfaces utilisateur
JavaFX.
- Est-ce que je dois utiliser SQL pour la base de données ?
Vous êtes libres d’utiliser la base de données que vous voulez. Pensez toutefois à
être explicite sur sa réalisation dans le rapport.
- Dois-je fournir un schéma entité relation de la BDD ?
C’est fortement recommandé mais pas obligatoire.
- Puis je utiliser des designs patterns qui n’ont pas été vu au cours ?
Oui mais vous devez les définir, justifier leur utilisation et fournir des sources. Vous
devez dans tous les cas justifier leur utilisation. 
- Le rapport est-il important ?
Oui. Le rapport est une pièce centrale de votre projet et c’est le premier outil de
communication qui me servira à juger de la bonne réalisation du projet, pas
seulement du point de vue du code mais également de la méthodologie utilisée.
- Doit-on vraiment utiliser des Designs Patterns et implémenter la classe
Position qui est un conteneur générique ?
Oui. Une partie non négligeable des points sera donnée pour l’implémentation
adéquate des designs patterns comme vu au cours ainsi que pour l’implémentation
de la classe générique Position.
- Doit-on faire de l’encapsulation ou de l’héritage et du polymorphisme ?
Vous devez toujours en faire usage quand cela a du sens et ne pas le faire est
généralement un signe de mauvaise conception.
- Le genre et le thème du jeu qui m’ont été assigné ne me plaisent pas.
Puis-je en changer ?
Non. Les contraintes actuelles ne me permettent pas de pouvoir laisser libre le
genre et le thème des jeux. Je demande que vous respectiez ces contraintes.
Vous êtes toutefois libre de faire ce que vous voulez dans vos jeux tant que le
genre et le thème sont respectés.
- Je n’ai pas d’idées pour le jeu. Vous pouvez m’aider ?
Oui. Envoyez-moi un mail sans tarder et j’essaierai de vous répondre au plus vite
afin que vous puissiez vous lancer dans le développement.
- Puis-je faire un jeu qui existe déjà comme par exemple le sudoku ?
Oui mais vous ne pouvez pas reprendre un code déjà existant sur internet.
Triche = Zéro pour le projet et notification à la direction.
- Quel est le niveau de développement que vous attendez pour le jeu ?
Question très importante. Votre jeu doit être assez complet de façon à respecter
toutes les consignes qui vous ont été données. Il est impératif d’avoir une bonne
maitrise de votre gestion du temps. Evidemment, la complexité de ce qui été
développé sera prise en compte dans l’évaluation. Toutefois, entamer la
construction d’un jeu trop ambitieux risque de vous pénaliser si cela implique que
vous deviez bâcler votre rapport pour compenser ou omettre des fonctionnalités
demandées comme la gestion du score.
- Je n’apparais pas dans le tableau d’