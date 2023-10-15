# Contexte de la problématique :
## Clients
Géraldine Durant n'a plus beaucoup de temps pour s'occuper de la maintenances vu que chaque site est sur un hébergeur différents. Résultat, elle n'a plus le temps de travailler sur le développement.
## Métiers et besoin
Développeur web full stack qui veut qu'on développe une prestation de développement applicatif

# Partie prenantes au projet :
## Clients
Des petites entreprises voir des très petite entreprises
## Prestataire
Thierry Laloux, étudiant en TI en Bloc 2 à L'EPHEC

# Objectif du projet :
Développer un outil qui permet de centraliser la surveillance des différents sites où la maintenance est faites

# Profils utilisateurs : 
- Employés de la maintenance
- Clients des différentes entreprises 

# Fonctionnalités :
## Tableau de bord
Créer un tableau qui va afficher une liste de tous les sites et d'avoir un indicateur de leurs états
### Type d'utilisateur : Utilisateur autorisés
### Priorité : Haute

## Notifications
Mise en place d'un système de notification
### Type d'utilisateur : Utilisateur de la maintenance
### Priorité : Basse

# Exigences non fonctionnelles :
- Pouvoir disposer d'indices en cas de problèmes
- Un temps de réaction court
- Un écran dédié pour le tableau de bord et une interface de commande
- Un espace pour appliquer les tests sur les différents sites 

# Contraintes :
- Pouvoir investiguer un site en particulier et de le faire uniquement en ligne de commande
- Le produit doit être développer avec Python

# Gestion du projet :
## Modèle de développement
Une approche Scrum avec des réunions tous les 2 semaines pour une durée de 2 mois
## Plan du projet
- Phase 1: Dire ce qui a faire lors de la réunions
- Phase 2: Développer et test ce qui a été dit lors de la réunion
- Phase 3: Implémenter ce qui a été fais
- Phase 4: Analyser ce qui a été fait et la prochain itération
## MVP
Pour la première itération, on va d'abord développer une fonctionnalité pour suivre les différents type d'état sur un site (disfonctionnement, joignable, fonctionnel). Ce statut est consultable par la personne qui s'occupe de la maintenance qui peut voir si le site fonctionne parfaitement ou non et le réparer si il y a un problème.