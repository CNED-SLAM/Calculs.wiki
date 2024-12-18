L'idée est de montrer une des utilisations de Github pour la gestion de revue de code.<br>
Cela consiste à analyser le code d'un dépôt public et éventuellement de proposer des corrections. Le propriétaire du dépôt peut soit valider la proposition qui vient alors s'insérer dans le code existant, soit la rejeter, tout ceci en pouvant discuter avec la personne qui propose (pour avoir par exemple des précisions).<br>
Cette fonctionnalité est très puissante et permet à toute personne de faire des propositions sur n'importe quel dépôt public.<br>
<br>
Dans ce guide, vous allez jouer les 2 rôles : le propriétaire et l'intervenant qui propose une correction. Le but est que vous puissiez voir les 2 aspects.<br>
En faitk cette configuration est tout à fait possible : on peut très bien faire des propositions sur un dépôt dont on est propriétaire.<br>
<br>
<strong>Important :<br>
Pour suivre ce guide, vous devez préalablement avoir suivi le guide  "Lier Visual Studio à Github", présent dans ce même wiki et directement accessible avec ce lien :<br></strong>
<a href="https://github.com/CNED-SLAM/Calculs/wiki/Lier-Visual-Studio-%C3%A0-Github">https://github.com/CNED-SLAM/Calculs/wiki/Lier-Visual-Studio-%C3%A0-Github</a>


<h1>1. Récupérer un projet pour la revue de code</h1>
Imaginons que le projet vu dans le guide précédent (projet 'Calculs' qui a été déposé sur GitHub) a été créé par un autre développeur. Vous allez maintenant voir comment récupérer ce projet pour en faire la revue de code. <br>
En réalité, la procédure est un peu différente, en utilisant 2 dépôts séparés (celui du propriétaire du projet et celui du contributeur). En effet, dans ce cas on fait un <strong>fork</strong> du dépôt d'origine.<br>
Mais pour ce premier exemple, on ne va utiliser qu'un dépôt. Comme il n'est pas possible de forker son propre dépôt, on va faire un <strong>clone</strong> et gérer les modifications dans une <strong>branche</strong>. Tout ceci va être ewpliqué en détail.<br>
Donc ici on va imaginer que c'est vous-même qui avez décidé de gérer un travail de revue de code sur votre projet, pour ensuite "fusionner" votre travail que s'il vous paraît correct.<br>
<br>
Avant tout, il faut récupérer l'adresse du dépôt en ligne. <br>
Allez sur votre compte Github et plus précisément sur votre dépôt 'Calculs'.<br>
Cliquez sur le bouton vert "Code" puis, onglet HTTPS, cliquez sur l'icone sous forme de 2 petits carrés pour copier l'adresse du dépôt (l'adresse se termine par ".git").<br>
Mettez cette adresse de côté : vous en aurez besoin plus tard.<br>
<br>
Dans Visual Studio, fermez le projet en cours, avec le menu "Fichier > Fermer la solution".<br>
Vous retrouvez la fenêtre qui permet d'ouvrir un projet ou d'en créer un.<br>
Sélectionnez "Cloner un dépôt".<br>
Dans la zone de l'emplacement du dépôt, collez l'adresse que vous avez récupérée. Elle doit forcément se terminer par ".git". La zone du chemin local se remplit automatiquement mais attention, l'idée est d'enregistrer le clone dans un autre dossier que le projet d'origine. Donc pensez à changer le chemin. <br>
Ensuite, cliquez sur "Cloner".<br>
<br>
Si vous n'êtes pas dans l'onglet "Explorateur de solutions", cliquez dessus. Vous devriez retrouver la solution et le projet 'Calculs'.<br>
Cliquez sur la petite flèche à gauche du projet 'Calculs' pour dérouler son contenu. Vous devriez voir, entre autres, 'Program.cs'.<br>
Double cliquez sur ce fichier pour que son contenu s'ouvre au milieu.<br>
Vous retrouvez le code de l'application.


<h1>2. Réaliser la revue de code</h1>

<h2>2A. Créer une branche</h2>
Lorsqu'on clone un projet ou qu'on crée un Git sur un projet, le code est par défaut sur une branche principale (appelée "master").<br>
A tout moment, il est possible de créer une branche associée à la branche "master". C'est en quelque sorte une sous-branche.<br>
Lorsqu'on crée une branche, c'est un peu comme si on faisait une copie de la branche du dessus.<br>
Cependant, une fois dans la branche, toute modification du code n'affectera pas le code de la branche du dessus.<br>
On travaille donc de façon isolée. <br>
Il est ensuite possible de fusionner la branche avec le code qui est sur la branche du dessus, ou de laisser la banche sans jamais fusionner et ensuite, garder la branche ou la supprimer.<br>
Ici, on va utiliser la branche pour faire des propositions de corrections, dans le cadre de la revue de code.<br>
<br>
Pour créer une branche, allez dans le menu "Git > Nouvelle branche".<br>
Donnez un nom à la branche (par exemple "relecture").<br>
Remarquez qu'elle est basée sur "master".<br>
Laissez coché "extraire la branche" et cliquez sur "Créer".<br>
Vérifiez que vous êtes sur la branche "relecture" en regardant tout en bas à droite : le nom de la branche est marqué.<br>
Vous pouvez aussi le voir à droite, en allant dans l'onglet "Modifications Git" (si cet onglet n'est pas visible, allez dans le menu "Affichage > Modifications Git") : le nom de la branche apparait en haut.<br>
<br>
Vous pouvez maintenant faire tout ce que vous voulez dans le code : cela n'affectera pas le code dans la branche "master".

<h2>2B. Modifier le code</h2>
Le but est de proposer une modification au niveau du code. Par exemple, on remarque que, aussi bien pour le choix 1 et 2, deux nombres aléatoires doivent être créés :<br>
<br>
val1 = rand.Next(1, 10);<br>
val2 = rand.Next(1, 10);<br>
<br>
L'idée est d'éviter cette répétition de code en plaçant les 2 lignes au-dessus des tests sur les choix et enlevant les 2 lignes dans les 2 tests.<br>
Une fois la modification faite, pensez à enregistrer et tester le programme pour voir s'il marche toujours correctement.

<h2>2C. Envoyer les modifications vers GitHub</h2>
Avant tout, il faut commencer par valider (commit) et pousser (push) les changements effectués dans notre branche. Voici comment faire :<br>
<br>
A droite, allez dans l'onglet "Modification Git".<br>
Remplissez le message. Par exemple : "Eviter une répétition de code.".<br>
Les messages des commits doivent être courts mais explicites pour mieux se rappeler du but de chaque commit.<br>
Sous la zone du message, ouvrez le combo avec la petite flèche et sélectionnez 'Valider tout et pousser" (commit and push). <br>
Cela permet d'enregistrer les modifications, au niveau de la branche, dans le git local à Visual Studio (commit), mais aussi d'envoyer les modifications vers GitHub (push). Au bout d'un moment, remarquez le message "relecture de origin envoyé avec succès".<br>
Si vous retournez sur GitHub ou que vous actualisez la page de GitHub (si elle est restée ouverte), vous allez voir que maintenant, il y a marqué "2 branches". Si vous cliquez sur "2 branches", vous retrouvez la banche "master" et maintenant, aussi votre branche.

<h2>2D. Demander la prise en compte des modifications (Pull Request) </h2>
Vous allez pouvoir maintenant informer le développeur responsable du code (et donc de la branche master) de vos propositions de modifications, en lui envoyant une requête "Pull Request" (demande de tirage). <br>
<br>
Dans Visual Studio, allez dans le menu "Git > GitHub > Nouvelle demande de tirage (pull request)".<br>
<br>
Normalement, un nouvel onglet s'est ouvert au centre avec :<br>
- au centre, le fichier modifié avec la version avant, la version après ;<br>
- à gauche, 2 zones de texte normalement préremplies avec le texte précédent : la zone du haut doit contenir le titre du message, celle d'en dessous, son contenu (car le but est d'envoyer un message au propriétaire du dépôt).<br>
Ne modifiez pas le titre, en revanche le but est d'être plus explicite dans le contenu du message. Par exemple :<br>
"Optimisation du code en n'écrivant qu'une fois la création de 2 nombres aléatoires."<br>
<br>
En dessous de la zone de texte, cliquez sur le bouton "Créer".<br>
Vous devriez obtenir le message "Créé avec succès".

<h2>2E. Gérer la demande de modifications</h2>

<h3>Recevoir de la demande</h3>
Le développeur à l'origine de la branche "master" va donc recevoir cette demande et va pouvoir l'analyser.<br>
Dans Github, au niveau du dépôt, au niveau du menu du haut, cliquez sur "Pull requests".<br>
Vous devriez voir une demande ouverte (1 Open), avec le titre "Eviter une répétition de code".<br>
<br>
Si vous cliquez sur ce titre, vous allez entrer dans le détail de la proposition.<br>
Le titre apparait en grand et, en dessous, 4 onglets sont proposés :<br>
<br>
Onglet "Conversation" : c'est là qu'il est possible de voir le détail du commentaire du contributeur, d'accepter ou refuser sa proposition et aussi de discuter avec lui. <br>
Onglet "Commits" : pour consulter le contenu du commit fait par le contributeur.<br>
Onglet "Checks" : (on ne s'occupera pas de cette possibilité).<br>
Onglet "Files changed" : pour voir les changements proposés dans le code (les ajouts en vert, les suppressions en rouge).

<h3>Consulter les corrections proposées</h3>
Avant d'accepter ou de refuser une demande, le propriétaire lit le message puis normalement, va dans l'onglet "Files changed" pour voir les modifications de code. Dans notre exemple, vous verrez en vert les 2 lignes de création de nombres aléatoires ajoutées avant les tests, et en rouge les 4 lignes supprimées (2 x 2 lignes).<br>
Des parties de code sont cachées, car non concernées, mais peuvent être affichées en cliquant sur les flèches (ou doubles flèches) à gauche.

<h3>Échanger avec le demandeur</h3>
A partir de là, le propriétaire peut par exemple demander des précisions en envoyant un message à l'auteur du "pull request". Cliquez sur l'onglet "conversation" (à gauche) pour revenir sur l'écran précédent. Effectivement, vers le bas de la page, il y a une zone pour écrire un message :<br>
<br>
Écrivez un message. Par exemple :<br>
"Est-ce que cela permet d'optimiser l'exécution ?".<br>
<br>
Remarquez en dessous 2 boutons :<br>
- "Close with comment" si on veut juste envoyer un message et fermer la conversation ;<br>
- "Comment" si vous voulez envoyer un commentaire en attendant une réponse.<br>
Cliquez sur "Comment".<br>
Remarquez que votre message s'est ajouté plus haut, dans le fil de discussion.<br>
<br>
De retour dans Visual Studio, allez dans le menu "Git > GitHub > Voir les demandes de tirages (pull requests)".<br>
Vous êtes redirigé ver le dépôt GitHub, mais normalement dans votre dépôt (celui du contributeur). Pour rappel, cet exemple a été fait en vous donnant les 2 rôles : propriétaire du code et contributeur.<br>
Vous êtes positionné sur l'onglet "Pull requests" et vous pouvez cliquer sur le titre du pull request ("Eviter une répétition de code").<br>
Dans le fil de discussion, vous pouvez ajouter une réponse. Par exemple : <br>
"Cela n'optimise pas l'exécution mais permet juste d'éviter la répétition de code".<br>
Puis cliquez sur "Comment".<br>
Normalement, si les comptes étaient séparés, en qualité de contributeur, vous n'auriez que le bouton "Comment".

<h3>Accepter ou refuser la demande</h3>
À tout moment, le propriétaire peut accepter ou refuser la demande.

<h4>Accepter une demande</h4>
Sur le site GitHub, dans la conversation, cliquez sur "Merge pull request" (placé en dessous de l'ajout du commentaire).<br>
Une confirmation est demandée : cliquez sur "Confirm merge".<br>
<br>
Dans Visual Studio, retournez dans le menu "Git > GitHub > Voir les demandes de tirages (pull requests)".<br>
Vous êtes à nouveau redirigé vers Github où cette fois, il est marqué qu'il n'y a plus de "pull requests" ouvert.<br>
<br>
Vérifions que la branche principale (master) a bien été mise à jour. Cliquez sur l'onglet "code" :<br>
Remarquez le message "Merge pull request" qui confirme que le merge a été fait. Pour s'en persuader, vous pouvez soit télécharger le code (avec le bouton "Code" et en cliquant sur "download zip") puis aller voir directement le contenu du fichier "Program.cs", soit vous pouvez aller le voir directement ici, en ouvrant le dossier "Calculs" puis le fichier "Program.cs".

<h4>Refuser une demande</h4>
Pour tester le refus, faites une nouvelle demande (modifiez du code dans Visual Studio, testez, dans l'onglet "Modifications Git" mettez un message puis "Valider tout et pousser", puis "Git > Github > nouvelle demande", mettez un message puis "Créer").<br>
Sur le site GitHub, allez dans la conversation du nouveau "pull request" puis cliquez directement sur "Close pull request" (vous pourriez aussi renvoyer un message).<br>
<br>
Dans Visual Studio, allez dans le menu "Git > GitHub > Voir les demandes". <br>
Vous êtes redirigé vers Github montrant qu'il n'y a plus de demandes ouvertes.