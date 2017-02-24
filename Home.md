Welcome to the iziCMS wiki!

# Cahier des charges

## Introduction

La plupart des sites web affichent du contenu généré par un framework, un système de gestion de contenu ou simplement des scripts PHP ou ASP.  
Cependant, il reste une part de sites dits "statiques", créés "en dur" (HTML-CSS-JS seulement), qui n'ont pas vocation à être modifiés ou mis à jour fréquemment (sites vitrines pour des petites entreprises ou des particuliers, par exemple).  
Lorsqu'un tel site doit être mis à jour, c'est donc le fichier HTML qu'il faut modifier et remplacer sur le serveur hébergeur en utilisant une connexion FTP, par exemple. Cette tâche est simple pour utilisateur qui a des notions de développement web, mais pas pour un néophyte.

## But

Le but de cette application est de faciliter la mise à jour d'un site statique, sans avoir besoin d'installer un système de gestion de contenu (Wordpress, Joomla, ...).  
L'utilisateur devra pour cela se connecter à l'application et renseigner les informations FTP du site à modifier. iziCMS lui fournira ensuite une interface permettant d'éditer le contenu des pages désirées, ou seulement les éléments spécifiés (par exemple les paragraphes ou les éléments qui on la classe _.editable_).

## État de l'Art

Il existe tout un tas de "micro-CMS" qui permettent de faciliter la mise à jour et le déploiement de pages statiques (exemples [appernetic](https://appernetic.io), [Google Drive CMS](https://www.drivecms.xyz/), [Hugo](https://gohugo.io/) ...). Mais dans tous les cas, il faut créer un site depuis zéro en utilisant l'outil. Nous n'avons pas trouver l'équivalent d'iziCMS, c'est à dire un outil qui permet de reprendre un site statique déjà construit.

## Fonctionnalités

### Must-have

* Authentification
* Connexion FTP à un hébergement web de l'utilisateur
* Séléction des pages et des éléments modifiables
* Modification du contenu d'une page, 2 approches à étudier :
    * L'utilisateur va sur iziCMS, les éléments qu'il peut modifier sont éditable dans un éditeur de texte riche (exemple [Quill](http://quilljs.com/))
    * L'utilisateur va directement sur la page statique qu'il veut modifier, il éxécute un script js (via un bookmarklet, par exemple). Le script lui permet de s'authentifier auprès d'iziCMS, de modifier le contenu directement ([propriété contentEditable](https://www.w3schools.com/jsref/prop_html_contenteditable.asp) ou éditeur qui apparaît sur la page) et de le sauvegarder.

### Nice-to-have

* Versionnage des modifications
* Système de rôles (certains utilisateurs peuvent modifier moins de trucs)
* Modification des feuilles de style
* Création de nouvelles pages

# Conception

## Maquette

Les 4 vues principales de l'application :
* `websites.index`
* `pages.index`
* `pages.create`
* `pages.edit`

[![maquette](https://raw.githubusercontent.com/HE-Arc/iziCMS/master/maquette_iziCMS.png)](https://raw.githubusercontent.com/HE-Arc/iziCMS/master/maquette_iziCMS.png)

Il manque :
* `home`
* `login`, `register`
* `websites.create` (peut être inclue dans `websites.index`)
* `pages.update` (peut être fusionnée avec `pages.create`)
* `users.create` (au cas où on met en place le système de rôles)

## Modélisation

Schéma de simple de la modéflisation abstraite des données : 

[![schéma abstrait de données](https://raw.githubusercontent.com/HE-Arc/iziCMS/master/modelisation_iziCMS.png)](https://raw.githubusercontent.com/HE-Arc/iziCMS/master/modelisation_iziCMS.png)

Une table pivot est nécessaire pour lier les utilisateurs aux pages. On pourra éventuellement ajouter un champ rôle à cette table.  
Le champ `path` d'une Page référence le chemin du fichier à partir de la racine du site web.
Au cas où il ne peut pas être deviné automatiquement, le champ `link` serait un lien sur la page statique pour permettre la visualisation.  
Par la suite, une page pourrait avoir plusieurs `versions`, qui contiendraient les données dans un fichier JSON. Cela permettrait de faire un historique des modifications.