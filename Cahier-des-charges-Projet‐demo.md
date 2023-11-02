# Contexte de la problématique :
## Clients
Géraldine Durant est développeuse web full stack travaillant en freelance depuis 10 ans. Elle travaille notamment avec des PME et des TPME.
Elle fait du développement à la demande dans différentes technologies, de la mise en production et de la maintenance pour ses clients.
## Besoin
Aujourd'hui, elle prend beaucoup de temps à gérer la partie maintenance vu que chaque site est stocké sur un hébergeur différents et elle doit aller sur chacun des hébergeurs pour vérifier le fonctionnement du site. Donc, elle aimerait un site qui automatiserait cela afin d'avoir plus de temps pour la partie développement pour pouvoir obtenir des nouveaux clients potentiels.

# Partie prenantes au projet :
## Clients
M. Durant
## Prestataire
Thierry Laloux, étudiant d'EPHEC-TI en Bloc 2.

# Objectif du projet :
Développer un outil permettant de lui soulager cette tache de la maintenance. Cet outil permet de centraliser la surveillance des différents sites où la maintenance est faites vu que M. Durant n'a actuellement pas le temps de le programmer. Au départ, elle demande un soutien pour le développement de l'outil mais dès que le produit serait développée, elle le prendrais en charge pour la maintenance, le débuggage et d'autres choses.

# Profil utilisateur : 
M. Durant qui sera le seul utilisateur de cet outil.

# Fonctionnalités :
## Tableau de bord
Créer un tableau qui va afficher une liste de tous les sites et avoir un indicateur de leur état afin de vérifier si le site fonctionne.
### Priorité : Haute

## Notifications
Mise en place d'un système de notification sur son poste de travail principal pour avoir un temps de réaction plus court.
### Priorité : Basse

## Site web HTTP pour les tests
Création d'un site web HTTP qui vérifierait le code et d'autres paramètres du site avec des tests en cas de problème.
### Priorité : Haute

## Test des différents site
Réaliser une fonction qui va faire des tests sur les différents sites et qui sera utilisée sur le site HTTP.
### Priorité : Haute

# Demandes fonctionnelles :
- Pouvoir disposer d'indices en cas de problèmes
- Un temps de réaction court
- Un écran dédié pour le tableau de bord et une interface de commande
- Un espace pour appliquer les tests sur les différents sites 

# Contraintes :
- Pouvoir investiguer un site en particulier et de le faire uniquement en ligne de commande car c'est son interface de travail principal.
- Le produit doit être développé avec Python car c'est son outil de travail principal.

# Gestion du projet :
## Modèle de développement
Une approche Scrum avec des réunions toutes les 2 semaines pour une durée de 2 mois
## Budget
J'ai discuté avec M. Durant concernant le projet, et on a convenu un travail de 35h de développement pour 85€/h HTVA soit 2975 euros. Ce budget pouvant être modifié selon l'avancée du projet.
## Plan du projet
1) Tout d'abord on va développer le MVP.
2) On va mettre en place la Dashboard afin de centraliser les différents sites et les états suivis sur le site.
3) On va créer le site HTTP qui fera les différents tests en cas de problèmes sur le site web.
4) Enfin, on fera le développement des tests sur les différents sites afin qu'il soit exécuté sur le site HTTP créer juste avant.
## MVP
Pour la première itération, on va d'abord développer une fonctionnalité pour suivre les différents types d'état sur un site (dysfonctionnement, joignable, fonctionnel). Ce statut est consultable par M. Durant qui peut voir si le site fonctionne parfaitement ou non et le réparer s'il y a un problème.