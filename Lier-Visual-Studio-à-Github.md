GitHub est un site qui propose un serveur versionning qui permet, entre autres, de réaliser des sauvegardes intermédiaires d'un projet, de comparer des versions et de gérer un travail collaboratif sur un même projet.<br>
Dans ce guide, vous allez voir comment relier un projet Visual Studio à Github.<br>
<br>
Visual Studio Entreprise 2022 intègre nativement le composant pour lier un projet à Github. Contrairement aux versions précédentes, il n'y a donc rien à installer.<br>
<br>
<strong>Attention<br>
Le mode opératoire suivant a été fait par rapport aux versions (Visual Studio Entreprise 2022 version 17.12 mais aussi le site GitHub) utilisées au moment de la création de ce document. Il est possible que vous rencontriez des différences. Si vous n'arrivez pas à vous adapter, demandez de l'aide dans la zone d'échanges concernée.</strong>


<h1>1. Créer un compte sur le site Github</h1>
Si vous n'avez pas encore de compte sur Github, voici le mode opératoire. Cependant, il est possible qu'il y ait des différences : adaptez-vous ou demandez de l'aide, sachant que le but est de créer un compte gratuit.<br><br>

Allez sur le site de GitHub : https://github.com/<br>
Cliquez sur "Sign up" (normalement en haut à droite) pour créer un compte.<br>
Normalement votre adresse email est demandée : saisissez-la et passez à l'étape suivante.<br>
Ensuite, un mot de passe est demandé pour créer le compte : saisissez-en un et passez à l'étape suivante.<br>
Un 'username' est demandé. Ce sera votre pseudo sur Github. Saisissez-le et passez à l'étape suivante.<br>
Normalement, une étape de contrôle est proposée pour vérifier que vous êtes un humain.<br>
Ensuite, normalement, il faut saisir un code reçu par mail.<br>
Une fois le code saisi, vous devriez être redirigé vers la page d'authentification où vous devez saisir le 'username' et le 'password' pour vous connecter à votre compte.<br>
Lors de la 1ère connexion, généralement plusieurs questions sont posées pour évaluer votre profil. Vous n'êtes pas obligé de répondre en cliquant sur "Skip personnalization".<br><br>

Votre compte est maintenant créé.


<h1>2. Avoir un projet en local</h1>
Le but est de relier un projet avec un dépôt sur votre compte Github. Pour voir comment cela fonctionne, on va prendre pour exemple le projet 'Calculs' qui est d'ailleurs le projet de ce dépôt. Mais bien sûr, la démarche est la même pour tout projet.<br><br>

Allez sur le lien suivant :<br>
<a href="https://github.com/CNED-SLAM/Calculs/tree/08128f0f5325ccb22753e1bcdd0870eacc889e11"> https://github.com/CNED-SLAM/Calculs/tree/08128f0f5325ccb22753e1bcdd0870eacc889e11</a><br>
Cliquez sur le bouton vert "Code' puis sur "Download ZIP".<br>
Dézippez le fichier téléchargé et renommez le dossier (qui doit avoir un nom très long) en 'Calculs'. <br><br>

Il est conseillé de déplacer ce dossier dans un dossier que vous aurez préalablement créé pour contenir vos projets Visual Studio. Si vous avez déjà un projet de ce nom, vous pouvez l'utiliser.<br><br>

Entrez dans le dossier 'Calculs' et double cliquez sur le fichier 'Calculs.sln' (ou clic droit > ouvrir avec > Visual Studio Entreprise 2022).<br>
Si une fenêtre d'alerte s'ouvre, cliquez sur "Approuver".


<h1>3. Transférer le projet Visual Studio vers Github</h1>
Une fois le projet ouvert dans Visual Studio, voici la procédure à suivre pour le transférer sur Github. Cela va permettre de créer un dépôt dans Github et de faire les premières sauvegardes.<br><br>

Allez dans le menu Git > Créer un dépôt Git.<br><br>

Dans la fenêtre qui s'est ouverte, partie gauche, contrôle que "GitHub" est sélectionné.<br><br>

Partie droite "Initialiser un dépôt local", ne rien toucher : le chemin du projet est déjà sélectionné et les autres paramètres sont corrects. Cela va permettre d'enregistrer en local toutes les étapes du projet, à chaque fois que vous le demanderez en faisant un "commit".<br><br>

Partie "Créer un dépôt sur GitHub" : <br>
— Compte : normalement pour le moment aucun compte n’est relié. Ouvrez la liste déroulante et cliquez sur "ajouter un compte : GitHub, compte GitHub". Un onglet du navigateur s'ouvre. Si c'est le même navigateur que celui où votre compte Github est ouvert, alors il vous est directement proposé "Select user to authorize 'Visual Studio'" avec en dessous, votre compte avec le 'username'. Cliquez sur le bouton pour valider (normalement, le bouton se nomme "Continue"). Si vous tombez sur une page "Authorize Visual Studio' avec, en bas de page, le bouton "Authorize github" : cliquez dessus. Vous devriez obtenir le message "opération réussie".<br>
— Propriétaire : de retour dans Visual Studio, la zone 'Propriétaire' s'est automatiquement remplie avec le bon 'username'.<br>
— Nom du dépôt : de même, le nom du dépôt distant s'est automatiquement rempli.<br>
— Description : inutile de remplir cette zone.<br>
— Visibilité : sélectionnez bien "Public".<br>
Cliquez sur "Créer et envoyer (push" : cela va avoir pour conséquence de faire un premier "commiit" (enregistrement) dans le dépôt local et envoyer (pousser,  "push") ce commit vers le dépôt distant, pour avoir un double sur le dépôt distant.<br><br>

Si une petite fenêtre s'ouvre "GitHub Sign in" : cliquez sur "Sign with your browser". Vous devriez obtenir le message "Authentication suceeded".<br><br>

Dans le navigateur, retournez sur l'onglet du dépôt sur GitHub. Normalement vous devriez voir à gauche le dépôt 'Calculs' : cliquez dessus (ou si vous l'aviez fermé, retournez sur votre compte Github et cliquez sur votre dépôt : vous pouvez voir la liste des dépôts en cliquant sur l'icone de GitHub sous forme de chat).<br>
Le projet a bien été transféré. Remarquez les informations mentionnées au-dessus des fichiers :<br>
— 2 commits : 2 transferts ont été réalisés.<br>
— 1 branch : pour le moment il n'y a que la branche "master" qui est la branche principale. Vous verrez que pour proposer des correctifs, on travaillera sur une autre branche dans laquelle le projet sera copié, et ce n'est que si les correctifs conviennent, qu'ils seront intégrés (merge) à la branche "master".<br><br>

Sous Visual Studio, partie droite, allez dans l'onglet "Modifications Git" (si l'onglet n'est pas présent, affichez-le avec le menu "Affichage > Modifications Git").<br>
Un message signale qu'un nouveau dépôt a été créé, et surtout, le logiciel est prêt à enregistrer une nouvelle sauvegarde (commit) après avoir saisi un message. Pour le moment ce n'est pas possible car aucune modification de code n'a été faite.
