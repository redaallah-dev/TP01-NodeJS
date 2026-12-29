# TP01 – Partie 2 : Node.js et Express

## Contenu
- `app.js` : middleware CORS, middleware JSON, routes GET et POST.
- `server.js` : démarrage du serveur Express sur le port 3000.
- `server-tp1.js` : copie de l'ancien serveur du TP01.
- `student.js` : fichier conservé du TP01.
- `docs/REPONSES_QUESTIONS.md` : réponses aux questions du TP.
- `postman/TP01-Partie2.postman_collection.json` : collection à importer dans Postman.

## Installation et démarrage
Ouvrir un terminal dans ce dossier `backend`, puis exécuter :

```bash
npm install
npm run dev
```

Le serveur doit afficher :
`Serveur démarré sur le port 3000`

## Importer la collection Postman
Dans Postman, choisir Import, sélectionner le fichier :
`postman/TP01-Partie2.postman_collection.json`

La collection contient les tests GET, POST, OPTIONS et 404 demandés.

## GitHub
Le dépôt Git du TP01 se trouve dans `backend`. Exécuter les commandes depuis ce dossier :

```bash
git status
git add .
git commit -m "TP01 partie 2 - GET et POST"
git push
```

Ne pas exécuter `git init` et ne pas supprimer `student.js`.

`node_modules` n'est pas inclus dans le dépôt. Il sera recréé avec `npm install`.
