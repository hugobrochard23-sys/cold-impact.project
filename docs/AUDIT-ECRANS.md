# Audit des écrans v2 — approfondi (v154, téléphone)

Remplace la première version, jugée trop superficielle (et fausse sur un point : les « Dernières notes » sont **à garder**).
Méthode : chaque écran ouvert sur téléphone simulé avec données de démonstration ; **chaque contrôle visible cliqué un par un** (≈70 clics, captures dans `docs/audit-ecrans/`) ; lecture du code pour les chemins d'accès (menu, routes) ; recherche sur Pronote, Papillon, ENT/MBN, Parcoursup.
Non vérifié : vrai téléphone, vrais comptes, parcours Carnet/Parcoursup/ancien accueil au clic (plantage du script avant ces écrans : lus à partir des captures et du code), certains retours d'Ada dépendent des données de démonstration.

## A. Critères utilisés (à compléter par toi)
1. **Utile** : répond-il à une question que l'élève se pose vraiment ? 2. **Répété** : même info ailleurs ? 3. **Remplaçable par un graphique/une couleur ?**
4. **Anti-stress** : rien de rouge, pas de pression, rien qui « harcèle ».
5. **Atteignable** : un chemin visible depuis le menu ? 6. **Vocabulaire** : même mot partout ?
7. **Temps jusqu'à la première valeur** (première ouverture avec 0 donnée).
8. **États** : vide, chargement, erreur, hors connexion. 9. **Toucher** : cibles ≥ 44 px, texte ≥ 14 px, contraste.
10. **Découvrabilité des gestes** (glisser = archiver) : sinon invisible. 11. **Annuler** après une action.
12. **Mineurs / RGPD** : accord parental, données minimales, pas d'enregistrement de tiers.
13. **Coût** (IA) : un écran qui déclenche de l'IA doit le dire.

## B. Constats, écran par écran

### Accueil « Aujourd'hui » (route `jour`) — bon, peu à changer
- Leçon prête → ouvre la leçon. Carte « Aujourd'hui » → Planning. Frise « Ta semaine » → Planning. Bien : 3 chemins, aucune action destructrice.
- ⚠ Le titre de l'écran est vide ; le tiroir l'appelle « Aujourd'hui » alors que l'écran « Planning » s'intitule aussi « Aujourd'hui » dans son en-tête (voir F, vocabulaire).
- ⚠ « Préparer avec Ada » (contrôle orange) a répondu « Je ne retrouve pas ce contrôle. Dis-moi lequel ? » avec les données de démonstration. À vérifier avec de vraies données : si cela arrive en vrai, c'est un bug sur le bouton le plus important de l'écran.
- Ta semaine : la frise est lisible ; drapeau = contrôle. Garder.

### « Cours » (route `planning`, en-tête « Aujourd'hui »)
- Cartes de cours colorées = bon (fiche au toucher ajoutée v154). Les « C'est fait » sont des cases : OK (un geste).
- ⚠ Un contrôle y apparaît 3 fois (pastille Contrôle, pastille Préparer, ligne d'état). → une seule pastille.
- ⚠ Seulement 3 cartes tiennent à l'écran (cartes hautes) : sur une journée de 8 cours, beaucoup de défilement. → mode compact quand > 5 cours.
- Choisir un jour (icône calendrier) : correct, mais un glissement gauche/droite entre jours serait plus naturel (à vérifier s'il existe).

### Notes (route `perf`, en-tête « Performances ») — l'écran le plus riche, globalement très bon
- Clic « Moyenne des matières » → feuille **Afficher** (moyenne, pondérée, pourcentage ; année/trimestre ; une matière) : utile, bien rangée.
- Clic sur une note → **fiche de la note** : coefficient, moyenne de classe, écart, impact sur la moyenne de la matière et générale. Excellent et unique ; à garder tel quel.
- Clic sur une matière → fiche : courbe, nombre de notes, meilleure/plus basse/dernière, **simulateur « Et si j'avais… »** avec coefficient, **objectif de moyenne**. Très fort, mais dense (4 blocs).
- **Décision (ton retour)** : garder les cartes « Dernières notes ». Retirer **la courbe quand il y a peu de notes** : avec 1–2 notes la courbe n'apprend rien. Règle proposée : < 4 notes → on affiche seulement la note (gros chiffre) ; ≥ 4 notes → courbe. Idem pour la grande courbe de moyenne en haut et les petites lignes de la liste « Matières ».
- ⚠ Noms tronqués (« Histoire-… ») dans les cartes de notes : raccourcir (« Hist-géo »).
- ⚠ Titre « Performances » alors que le tiroir dit « Notes ».

### Leçons (route `reviser`)
- Nouvelle leçon : formulaire clair (Photo/Galerie/Fichiers, consigne facultative, Commencer). Bien.
- ⚠ Le texte cite « Stockage › Cours, pour l'équipe » : Stockage n'est plus atteignable depuis le tiroir. Retirer la phrase.
- ⚠ « Commencer » sur une leçon a affiché « Leçon introuvable » avec les données de démonstration (leçon sans contenu). À vérifier en vrai ; sinon message d'erreur peu utile.
- Menu « … » (Recommencer / Changer de matière / Supprimer / Fermer) : « Fermer » est inutile, la feuille se ferme en touchant dehors.
- Fonction forte : photo de cours → leçon. À mettre plus en avant (c'est ce que Pronote/Papillon ne font pas).

### Discussions / Messages (route `chat`)
- N'apparaît dans le tiroir **que s'il existe d'autres humains** : bon (pas d'écran vide).
- ⚠ La barre du bas écrit à Ada, pas à la conversation (risque d'envoyer à Ada ce qu'on croit envoyer à un ami). Dans une conversation ouverte, remplacer la barre Ada par le champ de la conversation.
- ⚠ Les boutons Lu / Épingler / Silencieux / Archiver sont des gestes de glissement : invisibles pour un nouvel utilisateur. L'aide « Glisse… » est permanente → l'afficher une fois puis la retirer.
- 23 contrôles sur l'écran, dont 8 cachés sous le glissement : OK.

### Réglages (route `equipe`)
- Couleur : 21 contrôles (8 pastilles + 5 familles + teintes nommées + personnalisée). **Une rangée de 8 pastilles** suffit.
- « Matières en couleur » (activé par défaut) : option inutile.
- « Mode test » : outil de développement visible par tous → à cacher (appui long sur la version).
- « Version ? » : le « ? » indique une version non lue → bug.
- Arch Plus : fiche claire (39,99 €/an, membre fondateur 19,99 €, « Me prévenir à l'ouverture »). Honnête puisque Stripe est débranché. À garder tant que Stripe est off.
- Notifications : interrupteur + texte d'erreur « Bloquées : autorise-les dans le navigateur » : trop technique pour un élève.
- Carte « Accueil en widgets » (ancien écran d'icônes) : voir D.

### Parcoursup (route `espace`) — vu en capture
- Bloc « D'après tes notes » + chips + « Voir les formations » + « Mon dossier » : bien.
- ⚠ Gros bouton « Parler à Ada » : doublon de la coque (supprimer).

### Carnet (route `carnet`) — voir C
- **Aucun chemin visible** : pas dans le tiroir. On n'y arrive que si Ada l'ouvre. En pratique, personne n'y va.

## C. Réponse : à quoi sert le Carnet ? Le supprimer ?
Il a été conçu comme **Granola** : on enregistre un cours ou une réunion, Ada transcrit, puis écrit des notes « améliorées ». Trois problèmes :
1. Non atteignable (pas dans le tiroir).
2. **Fait doublon** avec Leçons (photo de cours → leçon) et avec « Dis-le à Ada » (capture).
3. **Risque juridique et de confiance** : enregistrer un professeur en classe sans accord est un problème (droit à l'image/voix, règlement intérieur). Je ne le mettrais pas en avant dans un produit vendu à des mineurs.
**Recommandation : retirer le Carnet de l'interface** (garder les données et le code, ne rien supprimer en base). Si une idée mérite d'être gardée : « Note rapide » = une ligne dans « Dis-le à Ada » qui se range dans la matière (déjà quasi possible).

## D. Réponse : supprimer l'ancien écran d'accueil à icônes ?
Oui. Il n'existe qu'en option (carte « Accueil en widgets » dans Réglages, éteinte par défaut), il remplace la coque actuelle, il double le tiroir, et il oblige à maintenir deux interfaces (+ le code de l'app iPhone native qui l'attend). **Recommandation : retirer l'option et la route `accueil`.** Réserve : vérifier l'app iPhone native avant (elle reçoit un message « home »).

## E. Ce qui manque (idées, classées par valeur/simplicité)
Ce que font les apps que tu veux remplacer, et ce qui n'est pas encore dans Arch :
| Source | Fonction | Dans Arch ? | Intérêt |
|---|---|---|---|
| Pronote | Absences/retards à justifier | oui (accueil) | — |
| Pronote | Rendre un devoir en ligne (photo) | non | moyen (dépend de l'écriture Pronote, non testé) |
| Pronote | Messagerie avec les profs | non | fort mais dépend de Pronote (écriture) |
| Pronote | Bulletins, compétences | bulletin en photo oui | ok |
| Pronote | Informations/annonces de l'établissement | non | moyen (lecture Pronote) |
| Papillon | Menu cantine | non | moyen, dépend du prestataire (Turbo Self, Izly…) |
| Papillon | Graphique de moyenne, notes sur 20 | oui | — |
| Papillon | Cours annulés/remplacés en temps réel + notification | partiel (cours annulé affiché) | **fort** : notification « cours annulé » |
| Parcoursup | Calendrier, vœux, dossier | oui | ok |
| Parcoursup | Aides : bourses, **aide mobilité 500 €** | non | fort pour boursiers (simple : une page « Mes aides » selon situation) |
| ENT / MBN | Messagerie, documents, actualités, liens | non | **non remplaçable** : c'est un portail à connexion unique. On peut seulement proposer un lien rapide vers l'ENT du lycée |
| Autres apps | Flashcards (Anki/Quizlet) | partiel (cartes) | **fort** : cartes générées depuis les leçons, révision espacée |
| Autres apps | Calendrier/agenda | oui (+ export .ics) | — |
| Autres apps | Pomodoro/focus | non | faible (nombreuses apps) |
| Autres apps | Pix (compétences numériques) | non | niche |
| Spécifique | **Simulateur de bac** (contrôle continu + épreuves, coefficients) | non | **très fort**, unique, s'appuie sur tes coefficients et notes déjà là |
| Spécifique | Dates du bac, vacances scolaires par zone | non | fort, données ouvertes, simple |
| Spécifique | Lettre/justificatif d'absence | non | moyen |
Ma sélection pour la suite (max valeur, min boutons) : **1. simulateur de bac**, **2. notification « cours annulé »**, **3. flashcards depuis les leçons**, **4. page « Mes aides »**, **5. lien rapide vers l'ENT**.

## F. Vocabulaire à unifier (ton hésitation « emploi du temps ou cours ? »)
| Tiroir | En-tête de l'écran | Proposé |
|---|---|---|
| Aujourd'hui | (vide) | **Aujourd'hui** |
| Cours | Aujourd'hui | **Emploi du temps** (titre = libellé du tiroir) |
| Notes | Performances | **Notes** |
| Leçons | Leçons | **Leçons** |
| Messages | Discussions | **Messages** |
| (engrenage) | Réglages | **Réglages** |

## G. Liste d'actions (à valider avant toute modification)
1. Coque : champ + micro + un bouton Ada (appui = parler, appui long = appeler).
2. Vocabulaire (F) : titres alignés sur le tiroir.
3. Accueil / Emploi du temps : un seul signalement de contrôle ; accueil = « prochain cours » + semaine.
4. Notes : **garder** les cartes ; courbes seulement si ≥ 4 notes ; noms raccourcis.
5. Parcoursup : retirer « Parler à Ada ».
6. Carnet : retirer de l'interface (et le « + » Nouvelle note), garder les données.
7. Ancien accueil à icônes : retirer l'option et la route (après vérif. app iPhone).
8. Réglages : couleur sur une rangée ; retirer « Matières en couleur » ; cacher « Mode test » ; corriger « Version ? » ; message de notifications plus simple.
9. Leçons : retirer la mention « Stockage », le bouton « Fermer » ; vérifier « Leçon introuvable ».
10. Messages : barre Ada retirée dans une conversation ; aide « Glisse… » une seule fois.
11. À vérifier avec de vraies données : « Préparer avec Ada » (« je ne retrouve pas ce contrôle »).
