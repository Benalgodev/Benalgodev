# Bénédiction Mulemba

**Intégration ERP et EDI.** Je fais circuler les factures entre un ERP, des plateformes et des clients, et je trouve où ça casse quand elles n'arrivent pas.

Chef de projet EDI en alternance dans un grand groupe, étudiant en systèmes d'information, licence d'informatique.

<table>
<tr>
<td width="50%"><a href="https://github.com/Benalgodev/edi-bridge"><img src="images/erp-hub.png" alt="erp-hub : Odoo 18, un hub, une plateforme ; chaque facture arrive une fois, et une seule"></a></td>
<td width="50%"><a href="https://benalgodev.github.io/facture-check/"><img src="images/facture-check.png" alt="facture-check : pourquoi cette facture serait rejetée, et le fichier réparé"></a></td>
</tr>
<tr>
<td><b><a href="https://github.com/Benalgodev/edi-bridge">Lire le code d'erp-hub</a></b><br>Python, PostgreSQL, Odoo, Docker</td>
<td><b><a href="https://benalgodev.github.io/facture-check/">Essayer facture-check en ligne</a></b><br>TypeScript, règles officielles EN 16931</td>
</tr>
</table>

### Où regarder selon votre métier

- **Recruteur, 1 minute :** [facture-check](https://benalgodev.github.io/facture-check/), bouton « Réparer ».
- **Responsable intégration, 5 minutes :** [les choix d'architecture d'erp-hub](https://github.com/Benalgodev/edi-bridge/tree/main/docs/adr) et [le test qui tue un worker en plein envoi](https://github.com/Benalgodev/edi-bridge/blob/main/tests/test_pipeline.py).
- **Chef de projet :** [le dossier d'intégration](https://github.com/Benalgodev/integration-playbook) : cadrage, flux, mapping SAP vers EN 16931 (cas fictif).

### Ce que je pratique

| | |
|---|---|
| **ERP** | Odoo 18 (API, comptabilité française) · IDoc SAP INVOIC02, en cours |
| **Échanges** | EDIFACT INVOIC, UBL, CII, Factur-X, EN 16931 |
| **Fiabilité** | idempotence, reprise sur incident, file d'attente, tests de pannes |
| **Outils** | Python, PostgreSQL, TypeScript, Docker, GitHub Actions |

Aussi : [einvoice-core](https://github.com/Benalgodev/einvoice-core), la bibliothèque de factures utilisée par le hub, et [annuaire-pa-watch](https://github.com/Benalgodev/annuaire-pa-watch), une veille des plateformes agréées.

**Contact :** [LinkedIn](https://www.linkedin.com/in/b%C3%A9n%C3%A9diction-mulemba-b056a1276/)

<sub>In English: ERP and EDI integration. I build reliable invoice flows between ERPs and platforms. Start with erp-hub.</sub>
