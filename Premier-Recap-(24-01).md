# HTTP

Protocole réseaux : HyperText Transfer Protocol. Il permet à un utilisateur d'envoyer des requêtes à l'addresse d'un serveur. 
Nous avons vu les requêtes GET et POST. Utilisation de POSTMAN.
Requête GET est une requête idempotente c-ad- qu'elle ne modifie pas la ressource qu'elle demande. GET ne sert qu'à récupérer du contenu, elle n'a pas de corps. 
On peut y passer des paramètres (?[nom paramètre]).
A l'inverse, la requête POST dans laquelle on spécidfie les données à envoyer dans le corps de la requête, permet d'envoyer des données à l'adresse du serveur pour modifier l'état de la ressource.

Pour mieux comprendre le fonctionnement des requêtes entre l'utilisateur et le serveur, nous avons modélisé grâce à un logiciel l'envoie et la réception des paquets. Ainsi nous avons pu voir que 
afin d'atteindre un site la machine communique avec le DNS qui pemret de renvoyer l'addresse IP du site afin de s'y connecter.

# GIT

Plateforme de versionnage permettant de stocker un ensemble de fichier en conservant la totalité des modifications selon la chronologie. Permet de travailler à plusieurs sur un même projet, de revenir
à une version antérieure et donc de développer plus efficacement en groupe.

| Commande git            |Utilisation									   |
|-------------------------|:------------------------------------------------------------------------------:|
| git init		  |initialise le dépot git en local.						   |
| git add .		  |ajoute tous les fichiers en stage.						   |
| git commit -m""	  |ajoute tous les fichiers du stage (pour écrire les modifications effectuées.)   |
| git remote		  |fait la connexion entre le repository local et git hub.			   |
| git push		  |envoie les fichiers commités du local vers le remote.			   |
| git pull		  |récupère les modifications fichiers de git hub pour les ajouter en local.	   |
| git status  		  |état du repository local.							   |
| git branch nomBranche   |créer une nouvelle branche.							   |
| git checkout nomBranche |change de branche.								   |
| git clone		  |clone le repository de git hub en local.					   |
| git merge		  |fusionne la branche active avec la branche nommée.				   |
| git checkout nomFichier |supprime les modification.							   |

Git workflow : pour avoir une gestion de projet efficace. Il faut créer une branche par ticket et faire une pull request avant de merger sur master. Il est nécessaire que master soit toujours fonctionnel.


# Modèle orienté objet

Permet d'avoir un code plus proche de la réalité que les codes dits procéduraux. Pour cela il utilise des objets (=instance de classe). Chaque classe possède des attributs qui sont les caractéristiques
des objets. On peut aussi retrouver des méthodes qui sont des actions effectuées avec les objets.

L'encapsultaion met en place des accesseurs qui permettent d'accéder à des attributs privés.

## Classes

nom écrit en PascalCase. Une classe est un "patron d'objet". Une classe peut avoir plusieurs méthodes et attributs. On peut instancier plusieurs objets à partir d'une classe. 

## Attributs

Les attributs peuvent être public, privés ou protégés. Les attributs en privé sont accessibles uniquement au sein de la classe tandis que ceux en public sont accessibles en dehors de la classe (à éviter).
Enfin les attributs protégés sont uniquement accessible au sein de la classe et par ses enfants. Par raison de sécurité on déclare les attributs en privé ou en protected. On permet leur accès via des getter et setter (accesseurs).

## Méthodes

Ce sont les actions avec les objets. Elles peuvent prendre ou pas des arguments. Elles peuvent retourner ou non un résultat. Une méthode peut avoir une visibilité (private et public). 
Elles sont en général en public et donc accessibles dans la classe et en dehors (si non private).

## Héritage$$

Des classes filles héritent des attributs et des méthodes d'une classe mère qui sont déclarés en protégés ou en public. La classe mère peut être instanciée. Les classes filles peuvent redéfinir 
les méthodes de la classe mère grâce aux mots clés : **virtual** pour la méthode de la classe mère et **override** pour la méthode de la classe fille. On appelle cela une surcharge de méthode.







