# Permissions, organisations and publishing

[Français](Permissions-et-publication) · **English**

## A role is not enough

One person may belong to an organisation, work on a particular session and own personal projects. Permissions combine role, resource and context: organisation membership, session assignment or project sharing. The API checks access; the interface uses it to show available actions.

## The organisation owns institutional training

Reassigning responsibility for a session does not transfer ownership. The organisation retains the published path and session history, and not every member acquires the same rights over learner data. Personal projects and portfolios follow separate rules: sharing a private project does not publish it, and portfolios are private until explicitly published.

## A private Kanban board and a public project page

Moving “Review navigation” from To do to In progress advances the project’s working revision. It does not update the editorial revision or the visitor view. These two light-mode screenshots show the same demo project.

![Private Atlas des ateliers board with To do, In progress and Done columns](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/0a74babd1bb75662e5f858e29cd3efe1702cfd36/captures/08-projet-kanban.png)

![Public Atlas des ateliers page showing descriptions and skills, without tasks](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/0a74babd1bb75662e5f858e29cd3efe1702cfd36/captures/09-projet-public.png)

If two tabs update the board, an action based on a stale revision must not overwrite newer work. Tests cover that conflict, the independence of revisions and the absence of Kanban data in public views.

## Select portfolio projects without changing their visibility

Camille includes Atlas des ateliers and Bibliothèque de ressources. Carnet des sentiers is public but can be omitted from this portfolio. The owner sees a private draft in the selector but cannot select it.

![Two public projects selected and a private project unavailable for selection](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/ad55a7a7b8edb5026e85ee9179a32efdd344ba2f/captures/12-portfolio-selection.png)

Saving the selection does not publish private projects or the portfolio itself. Once the portfolio is published, visitors see only the selection. Atlas des ateliers is featured; the other selected project and Camille’s skills appear below.

![Top of Camille’s public portfolio featuring Atlas des ateliers](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/23e658c56212d37a12f213ff1623802554e7d8b0/captures/04-portfolio.png)

![Public portfolio sections showing Bibliothèque de ressources and skills by domain](https://raw.githubusercontent.com/john7440/refuge-lms-showcase/680c70ddb97d54c7bdebec12625237a89b2f058c/captures/13-portfolio-projets-competences.png)

These rules cost more to specify and test than a simple administrator/user distinction. They prevent coordination rights from becoming automatic access to an entire cohort’s work or answers. Regression cases include organisation departure, reassignment and making a portfolio private again.
