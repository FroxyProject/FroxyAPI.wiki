Dans cette page, un tutoriel sur tous les éléments fournis par l'API sera montré.

* Date de début du projet: samedi 27 avril 2019
* Nombre de modules gérés par l'API: 2
* Liste des modules gérés par l'API:
    * [Langue](#Langue)
    * [Commande](#Commande)

Sommaire:
* [Initialisation](#Initialisation)
* [Langue](#Langue)
* [Commande](#Commande)

# Initialisation
Avant de parler des modules, nous allons voir comment créer et configurer un projet utilisant cette API.  
Comme ce projet a été réalisé avec Maven, ce tutoriel l'utilisera comme gestionnaire de dépendances.

## pom.xml
Après avoir créé votre projet sous Maven, il faut configurer ses dépendances.
1. Ouvrez le fichier "pom.xml"
2. Ajoutez dans la liste des repository celui de Spigot (https://hub.spigotmc.org/nexus/content/repositories/snapshots/) et celui de JitPack (https://jitpack.io)
3. Ajoutez la dépendance de Spigot et de l'API
4. Rechargez votre projet Maven. C'est tout !

[Exemple de pom.xml](https://gist.github.com/0ddlyoko/8a328f0afc134a2df056f42f5cfda962)

# Langue
* Depuis: 1.0

La langue est une chose importante en communication. C'est pour cette raison que l'API possède un gestionnaire de langues facile à utiliser et à configurer.  

## Les langues
Liste des langues supportées:
* Anglais (en_US)
* Français (fr_FR)

Pour ajouter une langue, vous devez créer un dossier contenant les langues.
1. Créez un dossier "lang"
2. Créez un fichier dans le dossier lang dont le nom sera le nom de la langue suivit de ".lang". Example de fichier: fr_FR.lang
3. N'importe où dans votre plugin, appelez la méthode "Froxy.register" avec comme paramètre le dossier lang ([Exemple](https://gist.github.com/0ddlyoko/987724c7d880b3f5123a058a72e83898))
- Le format des fichiers de langues est "key : message". ([Exemple](https://gist.github.com/0ddlyoko/f786d388fded1c0fd043ffd469254b84))
- Vous pouvez créer des valeurs qui changeront au fil du programme en mettant "{}" (sans les doubles guillemets) dans le message ([Exemple](https://gist.github.com/0ddlyoko/f786d388fded1c0fd043ffd469254b84)). Dans ce cas, le "{}" sera remplacé par une valeur lors de l'execution.

# Commande