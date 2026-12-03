# Permissions, organisations et publication

## Le rôle ne suffit pas

Une personne peut faire partie d’un organisme, intervenir sur une session précise et posséder en parallèle des projets personnels. Les permissions combinent le rôle, la ressource et le contexte : appartenance à une organisation, affectation à une session ou partage d’un projet. L’API vérifie les droits ; l’interface s’en sert pour afficher les actions disponibles.

## La formation appartient à l’organisme

Pour une session institutionnelle, changer de responsable ne change pas le propriétaire de la formation. L’organisme garde le parcours publié et l’historique de la session. Un mandat peut être réattribué, sans donner à tous les membres les mêmes droits sur les données des apprenants.

Les projets et portfolios personnels gardent leur propre logique. Donner accès à un projet privé à quelqu’un ne le publie pas. Un portfolio est privé par défaut et sa publication relève d’une action explicite.

## Un Kanban privé, une présentation publique

Prenons un projet déjà visible dans un portfolio. Son auteur déplace la tâche « Revoir la navigation » de « À faire » vers « En cours ». Le mouvement avance la **révision de travail** du projet, qui sert à vérifier si le tableau a changé entre-temps. Il ne modifie ni la révision éditoriale du projet ni le contenu visible par les visiteurs.

Deux vues du même projet de démonstration, en mode clair :

**Côté auteur :** « Revoir la navigation » est en cours dans le tableau de travail.

![Tableau privé Atlas des ateliers : colonnes À faire, En cours et Terminées](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/0a74babd1bb75662e5f858e29cd3efe1702cfd36/captures/08-projet-kanban.png)

**Côté visiteur :** la fiche montre ce que l’auteur a choisi de publier, sans le tableau ni le nombre de tâches.

![Fiche publique Atlas des ateliers : description et compétences, sans les tâches](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/0a74babd1bb75662e5f858e29cd3efe1702cfd36/captures/09-projet-public.png)

Si deux onglets modifient le même tableau, une commande fondée sur une ancienne révision ne doit pas écraser le travail plus récent. Les vérifications couvrent ce conflit, l'indépendance entre les révisions et l'absence de données du Kanban dans la vue publique. On peut ainsi suivre du travail inachevé sans le montrer ni bloquer une modification éditoriale qui n'a rien à voir avec lui.

## Le compromis

Cette séparation coûte plus cher à spécifier et à tester qu’un simple « admin ou utilisateur ». Elle évite qu’un pouvoir de coordination devienne automatiquement un droit de voir les travaux ou réponses de toute une promotion. Parmi les cas de régression à couvrir : un membre quitte une organisation, un mandat change, ou un portfolio repasse en privé.
