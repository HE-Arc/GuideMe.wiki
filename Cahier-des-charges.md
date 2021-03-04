# Cahier des charges
## Groupe 
Grégoire Rebstein, Ugo Crucy, Yohann Loison

## Objectifs
- Réalisé une application web en Django orienté ressources.

## Calendrier
- 22.02.21 : Début du projet

- 19.04.21 : Fin du projet

## Description
### Général 
*Guide Me* est une application web développé en Django. Le but est de regrouper des activités (loisirs, restaurant, sport, culture, ...) à faire dans une région donnée.

L’idée est que les utilisateurs puissent, via une carte, définir une zone et *Guide Me* recherchera toutes les activités présentes dans cette zone. La liste des activités peut ensuite être filtrer selon différents critères: genre, évaluation, ... 

L'application va pousser ses utilisateurs à se déplacer. *Guide Me* est donc pensé pour des périphériques mobiles et utilisera le concept de Mobile first.

### Activité
Une activité peut être de tout type: un centre sportif, un musée, un restaurant, ...
Chaque activité contient une brève description, des évaluations des utilisateurs et éventuellement un lien vers le site officiel de l'activité.

*Guide Me* est une application communautaire. Ainsi tous les utilisateurs peuvent ajouter ou modifier une activité. Il est d'ailleurs nécessaire que les utilisateurs participent au développement de *Guide Me* en ajoutant des activités car il n'y a pas de banque d'activité externe.

### Compte utilisateur
*Guide Me* possède un système de compte utilisateur avec authentification. 
Il est nécessaire de se connecter grâce à un compte pour créer, éditer ou évaluer une activité. Cependant, la recherche des activités peut se faire sans connexion ceci afin d'amélioré l'expérience utilisateur.

### Points principaux
* Chercher des activités dans un rayon saisit par l'utilisateur
* Activité (REST)(CRUD)
* Recherche (filtre : note, nom, distance, ...)
* Authentification
