# De la conception à la session : lancer une formation

Un organisme prépare une initiation au développement web. Il veut animer la première promotion dès maintenant, mais sait qu'il fera évoluer les exercices à partir des retours. Comment améliorer la prochaine formation sans modifier celle que les premiers apprenants ont suivie ?

## 1. Préparer et publier un parcours

L'équipe assemble les modules et les activités dans un brouillon. Une fois le programme prêt, elle publie la V1. Dans l'espace de l'organisme, les responsables retrouvent les parcours et les sessions au même endroit.

![Vue d'ensemble d'un organisme de démonstration, avec accès aux parcours et aux sessions](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/05-organisation.png)

## 2. Ouvrir la session et planifier les activités

Un administrateur habilité choisit la V1 publiée pour créer la session au nom de l'organisme. La session conserve une copie du contenu et la référence à la version utilisée. L'équipe place ensuite les activités dans le calendrier. Le suivi de la session évolue au fil de la formation, sans modifier la version du parcours qui lui a servi de base.

![Calendrier d'une session de démonstration, avec trois activités planifiées](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/07-calendrier.jpg)

*Les deux captures montrent des écrans réels avec des données de démonstration. Elles illustrent les étapes sans représenter la même session.*

## 3. Préparer la promotion suivante

Après la première session, l'équipe décide d'ajouter un atelier pratique. Elle publie une V2 du parcours et la choisit pour la prochaine session. La première promotion reste rattachée à la V1 : on peut encore expliquer ce qu'elle a réellement suivi, sans devoir reconstituer l'ancien programme à partir du brouillon actuel.

```mermaid
flowchart TD
    A["Brouillon du parcours"] --> B["V1 publiée"]
    B --> C["Promotion 1 : copie de la V1"]
    A --> D["Brouillon enrichi"]
    D --> E["V2 publiée"]
    E --> F["Promotion 2 : copie de la V2"]
```

**Le compromis :** conserver une copie par session prend plus de place et impose de distinguer le contenu de référence du suivi vivant. En échange, une amélioration du catalogue ne réécrit pas l'historique d'une promotion.

[Approfondir le versionnement des parcours et des sessions](https://github.com/john7440/refuge-lms-showcase/wiki/Parcours-et-sessions) · [Retour à l'accueil du Wiki](https://github.com/john7440/refuge-lms-showcase/wiki)
