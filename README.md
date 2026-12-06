# Ligue AEFE-UNSS ZAAO — application

Application de la Ligue sportive AEFE-UNSS, zone Afrique australe et orientale.

- `index.html` : l'application (une seule page).
- `data.json` : tout le contenu (actions, établissements, commission, rapports, news, résultats).
- `docs/` : les PDF et images ajoutés (règlements, dossiers, photos).
- `i18n.js` : traductions anglais et portugais.
- `ecussons/`, `flags/`, `*.svg` : charte graphique.

## Modifier le contenu
Ouvrir l'application, cliquer sur « Connexion admin » en bas du menu, coller la clé d'accès GitHub
(fine-grained token limité à ce dépôt, permission « Contents : Read and write »).
Les boutons « Modifier » et « + Ajouter » apparaissent. Chaque enregistrement met à jour `data.json`
ou ajoute un fichier dans `docs/` ; le site se met à jour en 1 à 2 minutes.
