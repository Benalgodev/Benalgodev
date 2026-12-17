# Bénédiction Mulemba

Intégration ERP et flux EDI. Au travail, je pilote des flux de facturation entre un ERP, des plateformes et de grands comptes. Ici, je construis les briques qui les rendent fiables.

**Commencer par là : [erp-hub](https://github.com/Benalgodev/edi-bridge)**
Un hub qui lit les factures d'un vrai Odoo 18 et les livre une fois, et une seule, même si un processus est tué en plein envoi. File PostgreSQL, idempotence, reprise après panne, tests contre Odoo à chaque commit.

| Projet | Ce que ça fait |
|---|---|
| [erp-hub](https://github.com/Benalgodev/edi-bridge) | Odoo → UBL EN 16931 → plateforme (fictive) → statut dans l'ERP. SAP IDoc et EDIFACT en cours |
| [einvoice-core](https://github.com/Benalgodev/einvoice-core) | La bibliothèque utilisée par le hub : modèle EN 16931, UBL, CII, Factur-X, Schematron officiels |
| [facture-check](https://github.com/Benalgodev/facture-check) · [essayer](https://benalgodev.github.io/facture-check/) | Montre pourquoi une facture serait rejetée et la répare, dans le navigateur |
| [integration-playbook](https://github.com/Benalgodev/integration-playbook) | Le dossier projet : cadrage, flux, mapping SAP → EN 16931, stratégie TVA (cas fictif) |
| [annuaire-pa-watch](https://github.com/Benalgodev/annuaire-pa-watch) | Veille hebdomadaire des listes officielles de plateformes agréées |

**Ce que j'y travaille** : connecteurs ERP, mapping, idempotence et reprise sur incident, concurrence PostgreSQL, EDIFACT, EN 16931

**Outils** : Python · PostgreSQL · Odoo · XML, Schematron · EDIFACT · TypeScript · Docker · GitHub Actions

Me contacter : [LinkedIn](https://www.linkedin.com/in/b%C3%A9n%C3%A9diction-mulemba-b056a1276/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Benalgodev/benalgodev/output/github-snake-dark.svg">
  <img alt="contributions" src="https://raw.githubusercontent.com/Benalgodev/benalgodev/output/github-snake.svg">
</picture>
