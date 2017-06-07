Bienvenue au Wiki de l'outil ScrumProjectsPlan!

# Introduction :
Le classeur SrumProjectsPlan était au début un outil simple pour le suivi des tâches surtout quand celles-ci présentent un énorme Backlog avec des tâches disparates.
Il utilise d’une manière intensive le formatage conditionnel pour mettre en évidence les tâches selon une typologie bien définie.
Par la suite, il a évolué pour permettre à un directeur de programme ou à un responsable qualité de suivre les actions sur plusieurs projets.
Finalement l’outil s’est ouvert à une autre dimension aussi agile que Scrum. Il permet ainsi de gérer les itérations ou sprint où tâche/action devient une Stroy et le type d’action devient un Module et le projet devient une Feature.
Le classeur Excel présente d’une manière univoque une Release. De futures Releases (classeurs) peuvent être générées par l’outil en migrant les stories non finies vers une nouvelle Release.
L’outil permet aussi de prendre des clichés de Snapshots. Ces derniers sont des classeurs Excel sans macro avec les données brutes pour un besoin de partage.
Le classeur pourra être enrichi par des graphiques autres que celui présenté par défaut.

# Protections :
Une protection automatique a été ajoutée au classeur (qui peut être inhibée par l’utilisateur)  afin de garantir :
* La protection des formules contre toute altération par erreur (verrouillage des cellules)
* La protection du formatage conditionnel contre toute amalgamation. En effet après la copie d’une cellule, la cellule destination hérite le formatage conditionnelle de la cellule initiale, ce qui n’est pas souvent apprécié par l’utilisateur (désactivation de la fonction Copie/Coller sur les cellules).

L’utilisateur peut à tout moment désactiver cette protection s’il veut adapter le classeur à sa convenance.
Pour ce faire :
1. Aller dans la feuille ‘Setting’ (cliquer sur le boutton ‘Setting’ en haut à gauche de la feuille ‘StoryMapping’
1. Actionner les boutons ‘DISABLE PROTECTION’ et/ou ‘ALLOW COPY/PASTE’
1. Cliquer sur le bouton ‘BACK’ en haut à gauche de la feuille ‘Setting’ pour revenir à la feuille précédente
1. Dans le menu ‘révision’, retirer la protection de la feuille et si nécessaire celle du classeur
1. Cette fois-ci la protection ne s’activera pas d’une manière instantanée (il se pourra que la protection soit rétablit quand vous actionner les autres boutons du classeur comme celui de la migration des données).

# Pour commencer :

**(1)** Nettoyez le classeur des données exemples fournies par défaut : Cliquer sur RESET DATA

**(2)** Paramétrer les données de configuration selon votre projet comme suit :

+ Cliquer sur le bouton ‘Setting’ en haut à gauche de la feuille ‘StoryMapping’.
+ Une fois dans la feuille ‘Setting‘ effectuer les changements suivants :

### Dans 'Setting':

1. Features : Entrer la liste des projets ou des Features : attention la liste ne doit pas dépasser le cadre en gras. Si le besoin se présente insérer de nouvelle lignes au sein de ce cadran.
Uniquement les deux colonnes sont utilisées par l’outil. La 3ème est juste pour rappeler quelques détails utiles à la planification.
1. Module : Adapter la liste des ‘Type/Module/Sprint/Version’. Même remarque que précédent, il faut respecter les limites du cadran gras.
Par l’occasion vous pouvez changer la couleur de ces cellules pour qu’elle s’applique sur votre tableau de bord des Stories.
D’autres couleurs sont proposées à droite de cette liste. Si l’un d’eux vous intéresse copier uniquement la mise en forme sur la liste ‘Type/Module/Sprint/Version’.
1. Status : Les libellés des statuts peuvent aussi être modifiés selon votre langue. Mais ne modifier que celles au sein du cadrant noir gras. Celles en dehors du cadrant (à gauche) doivent rester en anglais. 
La mise en forme de la police de caractère de ces statuts peut aussi être changée pour être reflétée par la suite sur les Stories du tableau de bord.
1. Debut/Fin : La plage des lignes pour lesquelles appliquer la mise en forme conditionnelle est à définir dans les 2 cellules ‘Stories/Tasks begin line’ et ‘Stories/Tasks end line’.
La feuille StoryMapping prévoit une zone de 999 stories, mais pour des raisons de performance n’appliquer la mise en forme conditionnelle que sur la ligne prévues pour le projet.
Commencer par une valeur acceptable pour le champ ‘Stories/Tasks end line’. Par la suite vous pouvez le réajuster si les nombre de stories dépassent cette valeur.
1. Priorité : De même pour la zone ‘Priorité’, respecter les limites du cadrant et modifier la couleur qui vous convient. L’effet de cette couleur sera uniquement sur la cellule ‘Priorité’ du tableau de bord ‘StoryMapping’.

+ Maintenant que vous aviez personnalisé la configuration, il faut appliquer ces changements sur le tableau de bord ‘StoryMapping’. Pour ce faire :
1. Revenir au tableau de bord en cliquant sur le bouton ‘BACK’ en haut à gauche de la feuille ‘Setting’.
1. Une fois dans la feuille ‘StroyMapping’ cliquer sur le bouton ‘UPDATE ALL Conditional format. ...’ et patienter un moment (la valeur de ‘Stories/Tasks end line’ affecte considérablement ce temps d’attente).

# Autres fonctionnalité :
1. Bouton [SHOW ACTIVES] : Ajoutez un filtre pour afficher uniquement les Story actives: "En cours", "Non démarré" et Story avec statut non encore renseigné.
1. Bouton [SHOW ALL DATA] : Permet d’une seule clique de désactiver tous les filtres appliqués. Utile surtout avant migration des données vers une nouvelle version de l’outil.
1. Bouton [APPEND NEW STORY] : Permet de se positionner après la dernière story pour permettre la saisie d’une nouvelle.
1. Bouton [COPY AS NEW STORY] : Ajoute à la fin des stories une nouvelle Story copie de la Story sélectionnée. IL suffit d’avoir le curseur sur la ligne de la Story à copier (pas en dehors !)
1. Bouton [SNAPSHOT] : Pour les gens qui n’aiment pas les classeurs avec macros. Ce bouton permet de générer une copie du classeur sans les macros (sans le code VBA). Le Snapshot est généré dans le répertoire en cours avec un suffixe indiquant la date et heure de génération.
6. Bouton [GOTO NEXT RELEASE >] : Actionner ce bouton une fois la release en cours est délivrée et vous voulez passer la release suivante. Le bouton génère une nouvelle copie du classeur mais retirant les Stories finies ou annulées.
>Les valeurs de la colonne ‘Ref.’ seront généré en conséquence afin qu’une Story aura une Ref unique quel que soit la release.
1. Bouton [< MIGRATE FROM ...] : Utile si une nouvelle version de l’outil est disponible dans Github et que vous vouliez profiter de ses nouvelles fonctionnalités sans retaper toutes les Stories.

	### Attention : 

	>Utiliser ce bouton sur la nouvelle version de l’outil

	>Avant de l’actionner il faut s’assurer que :
	>* Aucun filtre n’est activé sur l’ancien classeur (sinon uniquement les données filtrées qui seront migré vers la novuelle version)
	>* Il faut fermer l’ancien classeur concerné par la migration.
	>Ensuite une fois vous clique sur le bouton vous invite à choisir l’ancien classeur et puis le tour est joué.
	>Si un dialogue vous informer que qu’il y a une grande différence entre les deux versions, vous pouvez toujours continuer. Mais ce cas il faut vérifier si des données manquent ou sont au mauvais endroit.


# Evénements interceptés :

	L’outil effectue quelques opérations pour garder trace des modifications sur les cellules clés ‘Status’ et ‘Reviewed Date’ :
1. Colonne ‘Closure or Applied Date’ : La date de cloture est renseigné automatiquement si la Story est fermée ou annulé. Vous pouvez changer cette date par la suite et elle ne sera plus affectée par le changement de statut.
1. Colonne ‘LOG’ : Cette colonne trace tous changement dans les colonnes ‘Statut’ et ‘Date reviewed’. Si vous voulez voir l’ensemble de l’historique du LO, basculer via la fonction Excel d’Alignement ‘Renvoyer à la ligne automatiquement’ 

# Travailler avec les Sprints :

La cellule ‘Current Sprint / Week’ indique le semaine en cours ou la première semaine du Sprint actuel.
Vous pouvez ainsi cibler ce Sprint via un filtre sur la colonne ‘Target Sprint / Week’

# Travailler avec les Stories/Tasks :

Chaque ligne représente une Story et sont suivit dans la feuille ‘ReleasProgress’. Par contre les tâches, pour réaliser la Story, sont saisit dans la colonne ‘Task/Comment’ sans suivi de leur évolution.
Pour mon cas, j’utilise la convention suivante pour les tâches :
* Le préfixe ‘-‘ : tâche définie mais non encore commencée
* Le préfixe ‘+‘ : tâche réalisée
* Le préfixe ‘=>‘ : tâche En cours de réalisation

# Données modifiables :
Si le mode protection est activé (pour s’en assurer vérifier si dans ‘Setting’ les deux boutons ‘DISABLE PROTECTION’ et/ou ‘ALLOW COPY/PASTE’ sont coloriés en rouge), les cellules à ne pas toucher sont verrouillé et Excel ne vous permet de les modifier. Donc pas de souci 

