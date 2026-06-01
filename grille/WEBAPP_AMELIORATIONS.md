# Améliorations webapp grilles de correction

## Objectifs
- Stocker les notes directement dans la webapp (plus de CSV à exporter/importer)
- Avoir les noms des étudiants pré-chargés avec autocomplétion (évite les erreurs d'orthographe et les problèmes de séparateur décimal)

## Briques techniques

### Base de données (SQLite recommandé)
- Importer la liste officielle des étudiants depuis Agate (export Excel/CSV) → table `etudiants` avec ID Agate, nom, prénom, groupe, chargé TP
- Table `notes` liée par ID Agate : TD, note, date, correcteur

### Webapp
- Autocomplétion sur le nom étudiant (frappe "CHAZ" → suggère CHAZEAUD--MAGISTRELLO)
- Sauvegarde automatique à chaque notation (pas d'export manuel)
- Export Excel/CSV à la demande avec séparateurs corrects selon locale

### Bonus
- Vue d'avancement : quels binômes notés / pas encore notés
- Historique des modifications (qui a noté quoi, quand)

## À discuter
- Où héberger la DB par rapport à la webapp ?
- Workflow import liste Agate : manuel (upload CSV) ou automatique ?
