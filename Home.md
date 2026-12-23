# Pourquoi Refuge LMS est construit comme ça

**Français** · [English](English)

Refuge LMS réunit deux usages qui se croisent : apprendre et montrer ce qu’on sait faire, d’un côté ; organiser des formations et suivre leur déroulement, de l’autre. Ce wiki explique les décisions qui permettent de faire cohabiter ces usages.

## Les sentiers du code · Série interactive

Deux personnes demandent la dernière place d’une formation. Qui l’obtient ? Explorez cette question et les autres choix de conception de Refuge LMS en 18 épisodes de 40 secondes.

[![Ouvrir Les sentiers du code, la série de 18 épisodes interactifs](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/69b79092e5bd36811d734a165bef3e383b1f2e2f/captures/les-sentiers-du-code.jpg)](https://john7440.github.io/refuge-lms-showcase/)

**[▶ Ouvrir la galerie](https://john7440.github.io/refuge-lms-showcase/)** · [Lancer le premier épisode](https://john7440.github.io/refuge-lms-showcase/#episode-01) · [Sommaire des 18 épisodes](https://github.com/john7440/refuge-lms-showcase/wiki/Les-sentiers-du-code)

## Exemple de formation

**Pour commencer : [De la conception à la session : lancer une formation](https://github.com/john7440/refuge-lms-showcase/wiki/Lancer-une-formation).** Suivez la première promotion, de la publication du parcours aux retours qui permettent de préparer la suivante.

Pour voir les écrans en dehors de ce cas, ouvrez la [galerie de Refuge LMS](https://github.com/john7440/refuge-lms-showcase/blob/main/docs/Galerie.md).

## Les choix d'architecture

- [Architecture générale](https://github.com/john7440/refuge-lms-showcase/wiki/Architecture-generale) : pourquoi garder un seul backend métier et séparer certains processus en exploitation
- [Parcours et sessions](https://github.com/john7440/refuge-lms-showcase/wiki/Parcours-et-sessions) : comment faire évoluer un parcours sans réécrire ce qu’une promotion a suivi
- [Permissions et publication](https://github.com/john7440/refuge-lms-showcase/wiki/Permissions-et-publication) : qui peut agir sur une session, lire un projet ou voir un portfolio
- [Confiance et exploitation](https://github.com/john7440/refuge-lms-showcase/wiki/Confiance-et-exploitation) : du support à la supervision, en passant par les signalements et les règles configurables
- [Tests et exploitation](https://github.com/john7440/refuge-lms-showcase/wiki/Tests-et-exploitation) : comment vérifier les comportements métier, l’interface et la reprise en cas de panne

Les exemples utilisent des données fictives. Ces pages présentent les décisions et leurs compromis sans exposer le code privé ni les paramètres d’exploitation.
