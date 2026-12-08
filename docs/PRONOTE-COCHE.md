# Cocher un devoir dans Pronote depuis Arch — état au 2026-12-08

**Statut : non implémenté, non testé.** Raison : aucun compte de test utilisable.

## Ce qui est établi (lu dans Pawnote 1.6.2, `assignmentStatus`)
Requête Pronote : fonction `SaisieTAFFaitEleve`, onglet `Assignments` (88),
données `{ listeTAF: [{ E: 2 /* MODIFICATION */, TAFFait: true|false, N: <id du devoir> }] }`.
L'`id` est celui qu'Arch stocke dans `ext_id` (`pn:<id>`).

## Ce qui manque
- `pn/engine.js` (bundle Pawnote minifié, SHA épinglé) ne contient que la lecture (`TAFFait`) : il faut y ajouter un setter, republier le moteur et changer `ENGINE_SHA256` dans la fonction `pronote`.
- Test : le serveur de démo `demo.index-education.net` (autorisé dans le réseau) répond 200 mais refuse la connexion API (`PageUnavailableError` avec demonstration/pronotevs). Il faut un compte élève de test réel, ou un compte d'un établissement dont l'élève est d'accord.

## Licence
Pawnote est sous GPL-3.0-or-later. Le moteur est servi publiquement : pour un produit vendu, avis juridique ou remplacement nécessaire.
