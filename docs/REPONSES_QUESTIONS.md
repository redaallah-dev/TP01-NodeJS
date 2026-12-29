# Réponses – TP01, Partie 2 : Node.js et Express

## Partie C – GET

**1. Quel est le statut HTTP retourné ?**  
Le statut est `200 OK`.

**2. Combien d’articles sont reçus ?**  
Deux articles sont reçus.

**3. Quel est le format de la réponse ?**  
La réponse est au format JSON.

**4. Quelle différence entre `res.send()` et `res.json()` ?**  
`res.send()` envoie une réponse au client. `res.json()` envoie une réponse au format JSON et définit automatiquement le type de contenu JSON.

**5. Ajouter un troisième article, tester, puis revenir aux deux articles initiaux.**  
Pour faire le test, ajouter temporairement un troisième objet dans le tableau `stuff`, enregistrer `app.js`, puis refaire GET `/api/stuff` dans Postman. La réponse contient alors trois articles. Ensuite, supprimer le troisième objet, enregistrer le fichier et refaire GET : la réponse contient de nouveau les deux articles initiaux.

## Partie D – CORS

**6. Pourquoi le middleware CORS doit-il être placé avant les routes ?**  
Il doit être placé avant les routes pour ajouter les en-têtes CORS à la réponse avant que la route traite la requête. Ainsi, les routes peuvent être utilisées depuis une autre origine autorisée.

**7. Que se passe-t-il si `next()` est supprimé pour une requête GET ?**  
La requête reste bloquée dans le middleware, car le traitement ne passe pas à la route GET. Le client attend une réponse.

**8. À quoi sert `sendStatus(204)` pour OPTIONS ?**  
Il termine la requête OPTIONS avec le statut `204 No Content`, sans envoyer de corps de réponse.

**9. Qu’est-ce qu’une origine ?**  
Une origine est composée du protocole, du nom d’hôte et du port. Par exemple, `http://localhost:4200` et `http://localhost:3000` sont deux origines différentes.

## Partie E – POST

**10. Quelles données sont reçues par POST ?**  
Les données envoyées dans le Body JSON sont accessibles dans `req.body`. Dans le test, il s’agit de `title`, `description`, `imageUrl`, `price` et `userId`.

**11. Quel est le statut HTTP retourné par POST ?**  
Le statut est `201 Created`.

**12. Pourquoi les données envoyées par POST ne figurent-elles pas dans la liste après un nouveau GET ?**  
Parce que le code affiche les données avec `console.log(req.body)`, mais ne les ajoute pas au tableau `stuff`. Aucune instruction de stockage n’a été ajoutée.

## Partie F – Synthèse GET et POST

| Critère | GET | POST |
|---|---|---|
| Objectif | Lire les articles | Envoyer un article |
| Fonction Express | `app.get()` | `app.post()` |
| URL | `/api/stuff` | `/api/stuff` |
| Body dans ce TP | Aucun | JSON |
| Statut | `200 OK` | `201 Created` |
| Données | `res.json(stuff)` | `req.body` |

**Conclusion :** GET sert à consulter les articles. POST sert à transmettre les informations d’un nouvel article. Dans ce TP, le POST est une simulation : les données sont affichées dans le Terminal mais ne sont pas enregistrées dans le tableau.

## Tests Postman demandés

| Méthode | Route | Statut attendu | Résultat |
|---|---|---:|---|
| GET | `/` | 200 | Message de bienvenue |
| GET | `/api/stuff` | 200 | Deux articles |
| POST | `/api/stuff` | 201 | Message de confirmation |
| GET | `/api/stuff` | 200 | La liste reste inchangée |
| GET | `/contact` | 404 | Route inexistante |
| OPTIONS | `/api/stuff` | 204 | Corps vide |

## Remarque sur CORS

Postman permet de vérifier les en-têtes HTTP, mais il ne reproduit pas le contrôle CORS effectué par un navigateur. CORS est une règle appliquée par les navigateurs pour les requêtes entre origines différentes.
