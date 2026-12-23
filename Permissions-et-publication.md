# Permissions, organisations et publication

**Français** · [English](Permissions-and-publishing)

**Animation** · [Épisode 10 — Qui peut ouvrir cette porte ?](https://john7440.github.io/refuge-lms-showcase/#episode-10) · [Tous les épisodes](https://github.com/john7440/refuge-lms-showcase/wiki/Les-sentiers-du-code)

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

## Choisir ses projets sans changer leur visibilité

Camille prépare son portfolio. Elle retient « Atlas des ateliers » et « Bibliothèque de ressources ». « Carnet des sentiers » est public, mais elle peut choisir de ne pas l’afficher dans cette vitrine. Le brouillon privé est visible dans le sélecteur pour l’auteur, mais ne peut pas être coché.

![Sélection des projets du portfolio : deux projets publics cochés et un projet privé non sélectionnable](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/ad55a7a7b8edb5026e85ee9179a32efdd344ba2f/captures/12-portfolio-selection.png)

Enregistrer la sélection ne rend pas les projets privés publics et ne publie pas le portfolio. Le visiteur ne voit que la sélection que l’auteur a choisi de présenter une fois le portfolio publié.

**Côté visiteur :** sous « Atlas des ateliers », le projet mis à la une, on retrouve « Bibliothèque de ressources » et les compétences de Camille. Le projet non retenu et le brouillon privé ne figurent pas dans cette vue.

![Haut du portfolio public de Camille : profil et projet Atlas des ateliers mis en avant](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/04-portfolio.png)

![Sections publiques du portfolio de Camille : Bibliothèque de ressources et compétences classées par domaine](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/680c70ddb97d54c7bdebec12625237a89b2f058c/captures/13-portfolio-projets-competences.png)

## Le compromis

Cette séparation coûte plus cher à spécifier et à tester qu’un simple « admin ou utilisateur ». Elle évite qu’un pouvoir de coordination devienne automatiquement un droit de voir les travaux ou réponses de toute une promotion. Parmi les cas de régression à couvrir : un membre quitte une organisation, un mandat change, ou un portfolio repasse en privé.
