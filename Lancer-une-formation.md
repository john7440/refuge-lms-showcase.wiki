# De la conception à la session : lancer une formation

Un organisme prépare une initiation au développement web. Il veut animer la première promotion dès maintenant, mais sait qu'il fera évoluer les exercices à partir des retours. Comment améliorer la prochaine formation sans modifier celle que les premiers apprenants ont suivie ?

## 1. Préparer et publier un parcours

L'équipe assemble les modules et les activités dans un brouillon. Une fois le programme prêt, elle publie la V1. Dans l'espace de l'organisme, les responsables retrouvent les parcours et les sessions au même endroit.

![Vue d'ensemble d'un organisme de démonstration, avec accès aux parcours et aux sessions](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/05-organisation.png)

## 2. Ouvrir la session et planifier les activités

Un administrateur habilité choisit la V1 publiée pour créer la session au nom de l'organisme. La session conserve une copie du contenu et la référence à la version utilisée. L'équipe place ensuite les activités dans le calendrier. Le suivi de la session évolue au fil de la formation, sans modifier la version du parcours qui lui a servi de base.

![Calendrier d'une session de démonstration, avec trois activités planifiées](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/07-calendrier.jpg)

*Les deux captures montrent des écrans réels avec des données de démonstration. Elles illustrent les étapes sans représenter la même session.*

## 3. Suivre les présences pendant la formation

La première promotion participe à un atelier HTML. Les deux captures ci-dessous montrent la même séance, avec des comptes fictifs.

**Côté apprenant**, Camille voit la séance et la date limite. La confirmation porte sur son propre émargement.

![Confirmation d’émargement : horaire de l’atelier HTML, date limite et bouton de confirmation](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/ad55a7a7b8edb5026e85ee9179a32efdd344ba2f/captures/10-emargement-apprenant.png)

**Côté formateur**, la feuille distingue la présence renseignée par l’équipe et la confirmation de l’apprenant. Camille est présente mais n’a pas encore confirmé ; Noé a confirmé ; la présence de Lina reste à renseigner.

![Feuille du formateur pour le même atelier : trois apprenants, leurs présences et leurs confirmations](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/ad55a7a7b8edb5026e85ee9179a32efdd344ba2f/captures/11-emargement-formateur.png)

### Échanger dans la conversation de la session

Avant ce même atelier, Alex annonce que la séance de 9 h passe en salle B12. Camille accuse réception. Les participants autorisés peuvent ouvrir le fil depuis la page de la session, sans quitter leur espace de formation. Le bouton « Ouvrir dans la messagerie » permet de retrouver la même conversation dans la boîte de réception.

![Conversation de la session : Alex annonce que l’atelier HTML passe en salle B12 et Camille confirme avoir vu le message](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/2cd112e3098cff10ef29c65fe0858a24939c685e/captures/14-messagerie-session.png)

### Garder une trace avec le livret de suivi

Après l’atelier HTML, Camille consigne ce qu’elle sait faire et ce qu’elle aimerait encore travailler. Alex complète le bilan partagé : il note qu’elle sait structurer sa page et lui propose de créer un formulaire avec des libellés explicites, puis de le tester au clavier.

Les deux contributions restent dans la même période du livret. L’auto-évaluation est celle de Camille ; l’équipe pédagogique renseigne ses observations et ses conseils dans un espace distinct.

![Livret de suivi : auto-évaluation de Camille et bilan pédagogique d’Alex pour la période du 3 au 7 novembre](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/7c86472fe699baf22099b35d0a4ee44750e13b07/captures/19-livret-de-suivi.png)

### Vérifier ses acquis avec une évaluation

Après le conseil d’Alex dans le livret, Camille passe une courte évaluation sur les formulaires accessibles. Elle doit reconnaître les choix qui aident à utiliser un formulaire au clavier et avec un lecteur d’écran. Elle sélectionne deux réponses, puis valide sa tentative.

![Tentative de Camille avant validation : associer un libellé à chaque champ et garder le focus visible](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/15aab94f690d6707031361e9a11bcbb148a8af21/captures/20-evaluation-reponses.png)

Après validation, Refuge LMS calcule le score. Dans cet exemple, la correction est visible : Camille retrouve ses choix et voit lesquels sont corrects. Le livret conserve le conseil personnalisé d’Alex ; l’évaluation vérifie ici une notion précise.

![Résultat de la même tentative : score de 2 sur 2 et revue des réponses](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/15aab94f690d6707031361e9a11bcbb148a8af21/captures/21-evaluation-correction.png)

## 4. Préparer la promotion suivante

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
