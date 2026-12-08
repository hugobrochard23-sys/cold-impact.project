# Audit des écrans — v154 (téléphone)

Méthode : chaque route ouverte sur un téléphone 393×852 avec données de démonstration, contrôles visibles comptés, captures dans `docs/audit-ecrans/`. Rien n'a été modifié : c'est une liste de décisions à valider.
Non vérifié : vrai téléphone, vrais comptes, écrans cachés derrière un geste (feuilles, modales).

## Contrôles visibles par écran
| Écran | Contrôles | Remarque |
|---|---|---|
| Accueil (jour) | 9 | 5 viennent de la coque |
| Aujourd'hui (planning) | 11 | 5 « C'est fait » + « Préparer » |
| Performances | 18 | 8 notes + 4 matières cliquables |
| Leçons | 10 | correct |
| Discussions | 23 | |
| Réglages | 30 | dont 21 pour la couleur |
| Parcoursup | 9 | |
| Carnet | 9 | |
| Accueil « ancien » (route `accueil`) | 11 | reste de l'ancienne coque |

## Sur chaque écran : la coque (5 contrôles)
Menu · « + » · champ « Dis-le à Ada » · micro · bouton Ada (+ « Appeler Ada » caché).
**Trois entrées pour la même chose (parler à Ada) : champ, micro, bouton étoile.**
Proposition : champ + micro dans la même pilule, un seul bouton Ada (appui = parler, appui long = appeler).

## Doublons (même information deux fois)
1. **Accueil ↔ Aujourd'hui** : la carte « Aujourd'hui » de l'accueil liste les mêmes cours que l'écran Aujourd'hui. → garder UNE ligne « Prochain cours » à l'accueil, la liste complète seulement dans Aujourd'hui.
2. **Contrôle dit 3 fois** dans Aujourd'hui (pastille « Contrôle », pastille « Préparer », ligne « c'est pour aujourd'hui… ») et 2 fois à l'accueil (carte orange + drapeau de la frise). → une pastille unique, qui ouvre la préparation.
3. **Performances** : « Dernières notes » (cartes) et « Matières » (courbes) montrent chacune des notes par matière. → supprimer le carrousel ; la courbe de chaque matière, au toucher, ouvre le détail de ses notes (déjà le cas). Noms tronqués (« Histoire-… ») disparaissent avec.
4. **Parcoursup** : le gros bouton « Parler à Ada » double le bouton Ada de la coque. → supprimer.
5. **Carnet** : « Nouvelle note » double le « + » de la coque ; « À venir » (Démarrer/Préparer) double Aujourd'hui. → supprimer les deux, garder la recherche + les notes.

## À remplacer par du graphique / à alléger
- **Réglages > couleur** : 21 contrôles (8 pastilles + 5 familles + 9 teintes nommées + « personnalisée »). → une seule rangée de 8 pastilles.
- **Carnet, texte d'accueil** : démonstration « Toi / Ada » en police mono, longue. → une phrase.
- **Discussions** : phrase d'aide permanente « Glisse une discussion… ». → l'afficher une fois seulement.

## À retirer des Réglages (utilisateur final)
- « Mode test » (outil de développement) → caché derrière un appui long sur la version.
- « Matières en couleur » (activé par défaut ; une option de plus) → retirer.
- « Version ? » : s'affiche avec un point d'interrogation → bug à corriger.

## Risques de confusion
- **Discussions** : la barre du bas écrit à Ada, pas à la conversation ; l'élève peut croire écrire à un camarade. → masquer la barre Ada dans une conversation, ou changer le texte.
- Routes `moi` et `cours` affichent la même chose que `jour` : alias, sans impact.
- Route `accueil` (écran d'icônes avec horloge) : reste de l'ancienne coque, non atteignable depuis le tiroir ? À confirmer, puis supprimer.

## Décisions à prendre (ordre proposé)
1. Coque : fusionner les entrées Ada (−2 contrôles partout).
2. Accueil/Aujourd'hui : supprimer le doublon, une seule pastille contrôle.
3. Performances : retirer le carrousel.
4. Parcoursup + Carnet : retirer 3 boutons doublons.
5. Réglages : couleur sur une rangée, retirer 2 options, corriger « Version ? ».
6. Discussions : lever l'ambiguïté de la barre.
7. Supprimer la route `accueil` après vérification.
Après quoi seulement : verre liquide et animations.
