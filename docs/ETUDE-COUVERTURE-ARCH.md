# Arch · étude de couverture (8 déc. 2026, v139)

Question posée : l'app remplit-elle le cahier des charges, gère-t-elle **toute la vie** de l'élève (sport, musique, activités…), et où peut-on remplacer des boutons par des graphiques ? Règle de travail : **aucun bouton en plus** ; chaque ajout doit naître d'une phrase dite à Ada, d'un geste, ou d'un graphique qui remplace du texte.

Méthode : relecture complète du « Cahier des améliorations avant la vente » (Claude Doc), lecture du code (`/home/user/logiciel-ada`), des tables Supabase (`me_*`, `ada_*`, `ps_*`), des fonctions déployées (16) et des tâches planifiées (une seule : `ada-tick`, toutes les 10 min). Ce qui n'a pas été trouvé dans le code est noté « absent » ; ce que je n'ai pas pu confirmer est noté « à vérifier ».

## 1. Verdict

- **École : ~75 % du cahier est en place** (notes, devoirs, contrôles, leçons guidées, quiz, mémoire d'Ada, orientation Parcoursup, rappels, planning unifié).
- **Vie entière : ~15 %.** Le modèle de données est scolaire. Le foot, le piano, un job, un projet perso sont de simples événements sans catégorie, sans suivi, sans objectif. Arch sait *quand* l'élève fait du sport, pas *comment ça se passe*, ni que ça pèse sur ses révisions.
- **Vendre : ~40 %.** Les deux bloquants qui restent sont le **paiement** (aucun Stripe : les quotas existent, l'encaissement non) et l'**accueil de première minute** (pas de questionnaire profil/objectifs/« ce qui te pèse », pas de moment « waouh »).

## 2. Cahier des charges, section par section

| Section | État | Détail |
|---|---|---|
| Bloquants 1 (pas d'APK public) | Fait | lien unique `bienvenue.html` |
| 2 Pronote hors vente | Partiel | encore présent ; à garder « bêta » ; saisie manuelle OK ; **photo de bulletin / d'emploi du temps : absente** |
| 3 Connexion | Partiel | e-mail + code OK ; **Google : introuvable dans le code** |
| 4 Suppression de compte | Fait | `account` › delete, bouton Réglages |
| 5 Notes privées + RLS | Fait | audité avec deux faux comptes |
| 6 Clés réservées à l'admin | Fait | rôle admin côté serveur |
| 7 Abonnement | **Partiel** | quotas (chat 10/80, op 5/40) OK ; **paiement, portail, essai 7 j, code créateur : absents** |
| 8 Mineurs | Fait / à vérifier | accord parental OK ; politique de confidentialité publique à vérifier |
| Lien unique, guide iPhone | Fait | |
| Hors connexion | **Absent** | le service worker met en cache l'interface, pas les données (planning, devoirs, carnet) |
| Premier lancement (profil, objectifs, « ce qui pèse », waouh, offre) | **Partiel** | bienvenue.html : questionnaire vocal/texte (prénom, classe, ce qui pèse, souffler, activités régulières → rythme), offre de bienvenue ensuite ; manque : photo d'emploi du temps dans le parcours (existe dans Aujourd'hui/Cours) |
| Accueil adapté au profil, « prochaine action » | Fait | dashboard v137 + `today.js` |
| Ada : personnalité, règles, mémoire | Fait | écran « Ce qu'Ada sait de moi » dans `talk.js` |
| Ada : rendez-vous (matin, J-3, dimanche, 3 jours) | Fait (règles) | `ada-tick` sans IA ; **texte non personnalisé par l'IA** |
| Notes : saisie texte/voix | Fait | **photo de copie : absente** |
| Mauvaise note → parcours complet | Fait | cause, notions, leçon, quiz à 1 semaine |
| Devoirs : créneaux auto, « Aide-moi » | Partiel | créneaux OK ; **photo du cahier de textes absente** |
| Préparer un contrôle (plan dégressif) | Partiel | plan OK ; **contrôle blanc chronométré** à vérifier |
| Flashcards espacées | Fait | `me_cards` boîtes + échéances |
| Minuteur de concentration | Fait | `study.js` |
| Orientation Parcoursup | Fait | recherche, fiche, chances 3 niveaux, vœux, calendrier |
| Planning intelligent (Décaler, Je suis débordé) | Fait | `talk.js` |
| Export Google Agenda / .ics | **Absent** | |
| Objectifs perso (« courir 10 km ») + courbe | **Absent** | |
| Chat : signaler / bloquer / filtre mineurs | **Absent** | seulement dans l'ancien code Pronote |
| Équipe / Famille : partages interrupteur par interrupteur | Partiel | pas de vrai graphe d'amis |
| Carnet : journal du soir | **Absent** | |
| Stockage : quotas 500 Mo / 10 Go | À vérifier | |
| Support, page d'état, pages légales, sauvegardes | **Absent / à vérifier** | |

## 3. « Toute la vie de l'élève » : ce qui manque vraiment

Aujourd'hui `me_events` = titre + heure + `done`. Il n'y a ni **catégorie**, ni **suivi**, ni **objectif**. Conséquences concrètes :
1. « Foot mardi et jeudi » crée 10 lignes sans lien entre elles : pas de série, pas de bilan, pas d'objectif.
2. Ada ne sait pas qu'un tournoi samedi rend le DM de dimanche irréaliste.
3. Aucune courbe ne montre qu'on progresse ailleurs qu'à l'école (alors que le cahier le promet : « le même ton encourageant que pour l'école »).

### Proposition : un seul concept, **« Rythme »** (zéro bouton)
- Une table `me_tracks` (nom, catégorie : cours / travail / sport / musique / job / perso, cadence, objectif facultatif + date) et `me_events.track_id`.
- **Création : une phrase.** « Je fais du piano le mercredi, je veux jouer Clair de lune en mars » → la carte Oui/Non existante (`capture.js`) crée le rythme, les séances et l'objectif. Aucun écran de création.
- **Affichage : une rangée d'anneaux** dans Aujourd'hui, *seulement si l'élève a au moins un rythme* : un anneau par rythme = séances faites cette semaine / prévues. Appui sur un anneau = courbe de progression et prochaine séance (feuille, pas de nouvelle page).
- **Couleur par catégorie** partout (Cours, Aujourd'hui) à la place de la couleur unique actuelle des événements ; l'accent rose reste réservé à « maintenant ».
- **Séries en semaines, jamais en jours** (« 6 semaines de suite »), sans punition si une semaine saute : cohérent avec la règle anti-pression.
- **Ada s'en sert** : le contexte du prompt reçoit les rythmes ; son bilan du dimanche parle d'effort global (« 2 séances de foot, 3 de révision »), et la règle « pas de rattrapage la veille d'un match » devient possible.
- **Humeur/énergie** sans journal : un curseur à 3 positions glissé sur la carte du soir (déjà envoyée par `ada-tick`), stocké dans `me_mood`, affiché en courbe sur 4 semaines dans le bilan. Ada adapte la charge, ne juge pas.

Coût : 1 migration, ~150 lignes front (`capture.js` + `jour.js` + `week.js`), 1 déploiement de `ada` (contexte). Aucun bouton, aucun onglet.

## 4. Où un graphique remplace du texte ou un bouton

| Écran | Aujourd'hui | Remplacer par | Gain |
|---|---|---|---|
| Aujourd'hui | liste « Demain » + phrase « X est chargé » | **Frise de charge sur 7 jours** : une barre par jour (minutes prévues, empilées par catégorie), jour chargé en relief ; toucher une barre ouvre ce jour dans Cours | supprime 1 carte et 1 phrase, montre le débordement avant qu'il arrive |
| Aujourd'hui | carte Moyenne = un nombre | **courbe de 8 semaines** avec bande d'objectif (celui de Parcoursup) | le nombre seul n'indique pas la tendance |
| Notes | liste de matières | **mini-courbe par matière** + point sur la dernière note, matière « à travailler » = pente | une ligne = matière + tendance + alerte |
| Notes / Leçons | « carte des notions » en liste | **grille de pastilles** (vert maîtrisé, gris à revoir) comme dans le cahier | lisible en 2 s, pas de rouge |
| Leçons | cartes titre + statut | **anneau de maîtrise** par leçon + prévision « cartes dues cette semaine » (7 barres) | remplace « Réviser » : la barre du jour *est* le bouton |
| Cours | liste de jours | **trous du planning visibles** (temps libre en creux) pour y glisser une séance | Ada propose, on voit pourquoi |
| Parcoursup | liste de formations | **jauge 3 niveaux** sur chaque carte + **carte de France** en fond de la recherche | « Accessible / Ambitieux / Très sélectif » sans lire |
| Ada vide | 2 suggestions fixes | **1 suggestion contextuelle** choisie par les données (« 2 devoirs demain » / « ta note de physique ») | moins de choix, plus utile |
| Réglages | liste de réglages | « Ce qu'Ada sait de moi » en **nuage de souvenirs** supprimables au geste | confiance parents |

Gestes à préférer aux boutons : glisser vers la droite = « C'est fait », vers la gauche = « Décaler » sur toute ligne de devoir ou de séance (aujourd'hui ces deux actions sont des boutons).

## 5. Ordre proposé (par valeur de vente, sans bouton)

1. **Paiement** (Stripe Checkout + portail + statut `plan` lu par `gate.ts`) et **offre au moment de la limite** (le message 429 devient la carte). Sans ça, aucun revenu.
2. **Premier lancement** (questionnaire déjà présent ; v142 : activités → rythme, offre de bienvenue) : 5 écrans, une question chacun (profil → objectif n°1 → « ce qui pèse » → emploi du temps par photo → planning « waouh »), puis l'offre. C'est ce qui fait décider un abonnement le premier jour.
3. **Rythmes** (section 3) + frise de charge + couleurs par catégorie. C'est le cœur de « toute la vie ».
4. **Photo** : copie/bulletin, emploi du temps, cahier de textes (Gemini lit les images ; les 3 s'appuient sur la même carte de validation).
5. **Sécurité des groupes** : signaler, bloquer, filtre pour les moins de 18 ans, avant d'inviter des inconnus.
6. **Hors connexion des données** (planning/devoirs/carnet en local, resynchronisés).
7. Export `.ics` (un lien d'abonnement, pas un bouton de plus : dans Réglages).
8. Polissage visuel (après les fonctionnalités, comme demandé).

## 6. À ne pas faire
- Pas de nouvel onglet « Sport » ou « Musique » : un rythme est une couleur et un anneau, pas un écran.
- Pas de bouton « Voir les offres » permanent.
- Pas de séries quotidiennes ni de classement : contraires au cahier.
