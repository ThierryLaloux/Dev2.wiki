# Contexte de la problématique :
## Clients
Géraldine Durant est une développeuse web full stack travaillant en freelance depuis 10 ans. Elle collabore principalement avec des PME et des TPE, proposant des services de développement sur mesure dans diverses technologies, ainsi que la mise en production et la maintenance pour ses clients.
## Besoin
Actuellement, Geraldine consacre beaucoup de temps à la gestion de la maintenance, car chaque site est hébergé sur une plateforme différente, ce qui l'oblige à vérifier le bon fonctionnement de chaque site sur chaque hébergeur. Elle souhaite donc disposer d'un outil automatisé qui lui permettrait de libérer du temps pour se concentrer sur le développement et attirer de nouveaux clients potentiels.

# Partie prenantes au projet :
## Clients
Geraldine Durant
## Prestataire
Thierry Laloux, étudiant en Bloc 2 à l'EPHEC-TI.

# Objectif du projet :
Développer un outil qui soulagera Geraldine de la tâche de maintenance en centralisant la surveillance des différents sites. Au départ, elle demande un soutien pour le développement de l'outil mais une fois le produit développé, elle en assurera la maintenance, le débogage et d'autres tâches.

# Profil utilisateur : 
Geraldine Durant sera le seul utilisateur de cet outil.

# Fonctionnalités :
## Tableau de bord
Création d'un tableau affichant une liste de tous les sites avec un indicateur de leur état pour vérifier leur fonctionnement.
### Priorité : Haute

## Notifications
Mise en place d'un système de notification sur son poste de travail principal pour réagir rapidement en cas de problème.
### Priorité : Basse

## Site web HTTP pour les tests
Création d'un site web HTTP qui vérifiera le code et d'autres paramètres du site en cas de problème.
### Priorité : Haute

## Tests des différents site
Développement d'une fonction permettant de tester les différents sites, utilisée sur le site HTTP.
### Priorité : Haute

# Demandes fonctionnelles :
- Accès à des indicateurs en cas de problèmes
- Temps de réaction rapide
- Un écran dédié pour le tableau de bord et une interface de commande
- Un espace pour exécuter des tests sur les différents sites 

# Contraintes :
- Possibilité d'inspecter un site en particulier via une interface en ligne de commande car c'est l'interface de travail principal de Geraldine Durant.
- Le produit doit être développé en Python, qui est son outil de travail principal.

# Gestion du projet :
## Modèle de développement
Une approche Scrum avec des réunions toutes les 2 semaines sur une période de 2 mois.
## Budget
Après discussion avec Geraldine Durant, un budget de 35h de développement à 85€/h HTVA a été convenu, soit un total de 2975 euros. Ce budget peut être ajusté en fonction de l'avancement du projet.
## Plan du projet
1) Développement du MVP.
2) Mise en place de la Dashboard pour centraliser les différents sites et leur état suivis sur le site.
3) Création du site HTTP effectuant les tests en cas de problèmes sur le site web.
4) Développement des tests sur les différents sites pour leur exécution sur le site HTTP créer précédemment.
## MVP
Pour la première itération, développement d'une fonctionnalité permettant de suivre les différents état d'un site (dysfonctionnement, joignable, fonctionnel). Ce statut est consultable par M. Durant qui peut ainsi vérifier si le site fonctionne correctement et le réparer en cas de problème.