# Architecture overview

[Français](Architecture-generale) · **English**

**Watch in French** · [Follow a click from the interface to the server](https://john7440.github.io/refuge-lms-showcase/#episode-02) · [All episodes](https://github.com/john7440/refuge-lms-showcase/wiki/Code-trails)

## A modular monolith

Angular communicates with a Django REST API. Django keeps separate domains for learning paths, sessions, attendance, assessments, feedback, organisations, projects and portfolios. PostgreSQL is the source of truth for business data.

Publishing a new path version or transferring responsibility for a session can affect several records that must stay consistent. A shared transactional database handles these changes without passing state between services. One backend does not guarantee clean boundaries: responsibilities and access rules still need to be explicit. A service split would need to address a measured problem.

## Separate processes, one product

In the reference topology, an entry point serves the frontend and forwards requests to the web application. Feedback, attendance and maintenance processes share the backend code but can restart independently. Their interruptions must be observable without implying that the whole application is down.

PostgreSQL remains the transactional authority. Redis supports some communication and operational functions; it does not replace the business database. Migrations and backups are explicit operations outside routine traffic. This topology was tested in isolation; it does not claim production capacity or describe a public deployment.
