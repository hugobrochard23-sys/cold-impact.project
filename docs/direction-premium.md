# Arch : direction « premium » — remettre les idées en place

Document de travail. Tu valides par numéros (ex. « 3, 7, 12-20, pas le 9 »). Rien de ce qui suit n'est appliqué, sauf la v181 (voir §2).

## 1. Où on va (en une phrase)

Une app qui gère la vie scolaire d'un élève, où **chaque geste donne un retour net et agréable**, avec la dopamine de Duolingo et la polish de Clash Royale, mais **sans pression** : on récompense l'effort, jamais on ne punit l'absence.

La tension à regarder en face : tu veux que les gens y passent le plus de temps possible, et le produit s'interdit la pression (pas de rouge sur les notes, 3 notifications par jour maximum). Je propose de les concilier ainsi : **le temps passé doit venir du plaisir de l'usage, pas de la peur de perdre quelque chose**. Les séries (« streaks ») se comptent en semaines, pas en jours. Un jour manqué ne casse rien.

## 2. Auto-critique de ce que j'ai fait jusqu'ici (honnête)

1. **Le « liquid glass ».** Je n'ai ajouté qu'un fin liseré coloré de 1 px autour de quelques boutons. Ce n'est pas de la dispersion : la vraie dispersion déforme ce qui est derrière. Tu avais raison de ne pas voir de reflets. J'ai présenté ça comme plus abouti que ça ne l'est.
2. **L'étirement de page.** C'était un bricolage en JavaScript. Il déformait l'élément que le doigt touche, donc le geste « tremblait ». Je l'ai **retiré en v181** : l'iPhone garde son rebond natif, Android son effet natif. Plus fiable que mon imitation.
3. **Les animations d'arrivée.** Elles se lançaient à l'arrivée sur la page, donc **avant** que les données soient là, avec des délais ajoutés au hasard (0,05 à 0,9 s). D'où l'effet « en décalé » et « pas fini ». Le bon principe : une animation se joue **quand son contenu est prêt**, une seule fois, avec un rythme voulu.
4. **Mes captures.** Elles montrent le grain par défaut, pas ton moiré. Je vais faire mes captures avec tes réglages.
5. **Des détails traités un par un** (flèche, drapeau, barres) au lieu d'un **système** de mouvement. Il manque des règles communes : durées, ressorts, retours sonores et tactiles.

## 3. Ce que les meilleures apps font (sources)

- **Duolingo :** chaque animation a un « battement » (*beat*) même sans son, et le mouvement sert à créer de l'émotion. Les sons servent de boucle de récompense. Leur mascotte est animée avec Rive (machines à états : repos, parle, réagit). Sources : [Decoding Duolingo](https://medium.com/gdg-vit/decoding-duolingo-how-technology-design-can-shape-learning-journeys-8a37f48138fc), [Apple — Behind the Design](https://developer.apple.com/news/?id=jhkvppla), [Dissecting Duolingo's Design](https://medium.com/@assenavseolb/dissecting-duolingos-design-f1113a1db8cd). Ce sont des articles de blog, pas des études : à prendre comme des pistes.
- **Clash Royale :** les contrôles sont à l'écran et non enfouis dans des menus. Un minuteur visible (le coffre) crée l'attente. Le style visuel est le même dans les animations et dans l'interface. Sources : [The Rookies](https://discover.therookies.co/2020/02/24/game-design-ux-best-practices-detailed-breakdown-of-clash-royale/), [GameGrin](https://www.gamegrin.com/articles/what-can-online-apps-learn-from-clash-royales-user-interface).
- **« Juice » :** donner plus de retour que l'action n'en demande, pour qu'un geste paraisse important. Source : [arXiv 2011.09201](https://arxiv.org/pdf/2011.09201). Les éléments d'interface doivent arriver en douceur, pas apparaître d'un coup : [GameAnalytics](https://gameanalytics.com/?p=3400).
- **Défilement :** sur Chrome Android, `overscroll-behavior` ne contrôle que la lueur de bord et le « tirer pour rafraîchir » ; je n'ai trouvé aucune source sur un étirement de page automatique. Source : [Chrome Developers](https://developer.chrome.com/blog/overscroll-behavior).
- **Ce que je n'ai pas pu faire :** prendre des captures d'écran de Duolingo ou de Clash Royale. Je ne peux pas ouvrir ces apps ici. Si tu m'en envoies, je les analyse image par image.

## 4. Critères d'une app « premium » (ma grille d'audit)

| # | Critère | Où on en est |
|---|---|---|
| C1 | Réponse visible en moins de 100 ms à chaque toucher | Partiel (cartes et boutons qui s'enfoncent) |
| C2 | Un seul langage de mouvement (mêmes ressorts, mêmes durées) | **Absent** |
| C3 | Les transitions de page gardent le contexte (l'élément touché devient la page) | **Absent** (coupures) |
| C4 | Les animations jouent quand le contenu est prêt | **Faux aujourd'hui** (§2.3) |
| C5 | Chaque action réussie a une récompense proportionnée | Presque rien (une phrase « Bien joué ») |
| C6 | Son et vibration cohérents et coupables | **Absent** |
| C7 | Un personnage ou un fil conducteur (Ada) vivant | Un logo fixe |
| C8 | Aucune coupure, aucun saut de mise en page au chargement | Partiel |
| C9 | 60 images par seconde sur un téléphone moyen | **Non mesuré** |
| C10 | Respect de « réduire les animations » et accessibilité | Partiel |
| C11 | Cohérence : un même élément a toujours le même look | En cours |
| C12 | Pas de pression : récompenser l'effort, jamais punir | OK, à garder |

## 5. Cent idées (à valider par numéro)

Légende : **P1** = fort impact, faisable vite ; **P2** = bon, plus long ; **P3** = à explorer. *(Mes doutes sont notés entre parenthèses.)*

### A. Fondations du mouvement (le « langage »)
1. **P1** Trois ressorts officiels : *doux* (cartes), *vif* (boutons), *rebond* (récompenses). Plus aucune courbe au hasard.
2. **P1** Trois durées : 120 ms (toucher), 260 ms (apparition), 520 ms (grandes transitions).
3. **P1** Règle « jouée quand les données arrivent, une seule fois par visite », avec un petit squelette gris le temps du chargement.
4. **P1** Une cascade sobre : 40 ms entre éléments, maximum 6 éléments, jamais plus de 400 ms au total.
5. **P1** Tous les boutons : enfoncement net (échelle 0,96) avec ressort au relâchement.
6. **P2** Transition « l'élément devient la page » : toucher un cours l'agrandit en sa fiche.
7. **P2** Les feuilles (sheets) avec crans de hauteur et glissement du doigt au lieu d'un simple apparaître.
8. **P2** Retour par glissement depuis le bord gauche sur toutes les pages.
9. **P2** Chiffres qui se déroulent (la moyenne qui monte de 0 jusqu'à 13,12).
10. **P2** Mesure automatique des images par seconde dans mes tests, avec seuil d'alerte. *(indispensable pour ne rien casser)*

### B. Progression et arrivée sur l'accueil
11. **P1** La barre de progression du cours en cours : elle arrive vite, puis ralentit jusqu'à son point exact (ton idée).
12. **P1** Les barres de « Ta semaine » : montée en cascade de gauche à droite avec un léger dépassement.
13. **P1** Le drapeau d'un contrôle : il se déplie puis vibre (déjà fait, à rejouer au bon moment).
14. **P1** Les courbes se tracent en 1 s avec un point qui voyage au bout.
15. **P2** Un anneau de « journée » (cours + tâches faites) qui se remplit à l'ouverture.
16. **P2** À l'ouverture de l'app : un geste d'Ada (clin d'œil) puis les cartes. Jamais plus de 1,2 s.
17. **P2** Le cours qui commence : la carte prend la lumière de sa couleur pendant 2 s, puis se calme (pas de néon).
18. **P3** Mise en avant « il te reste 15 min » avec un sablier discret.
19. **P2** Passage jour → soir : la lumière du fond change de teinte en douceur.
20. **P3** Le fond suit la matière du cours en cours (teinte légère).

### C. Récompenses (la dopamine « pro »)
21. **P1** Cocher un devoir : la case se remplit en ressort, une coche se dessine, la ligne se barre, un petit éclat. 600 ms.
22. **P1** Finir toutes les tâches du jour : l'anneau se ferme avec un son et une phrase d'Ada.
23. **P1** Réussir une série de révision : bilan avec points d'effort qui s'additionnent (pas de « perdu »).
24. **P2** Série **hebdomadaire** (semaines actives), jamais quotidienne. Un jour sans app ne casse rien.
25. **P2** « Quêtes » du jour : trois micro-objectifs (comme Duolingo), reconnus à la fin.
26. **P2** Niveau de duel et paliers : animation de montée de palier (déjà des points ; il manque la mise en scène).
27. **P2** « Coffre de révision » à la Clash Royale : un coffre qui se remplit avec ton effort de la semaine et s'ouvre le dimanche (récompense : un bilan d'Ada, un badge). *(Risque : trop de jeu pour une app scolaire ; à valider.)*
28. **P2** Badges rares et beaux (« Premier 15 », « Semaine complète »), exposés dans un coin discret.
29. **P2** Récompense surprise **rare** (1 sur 8) : une phrase différente d'Ada. *(Éthiquement fragile si on abuse : je plafonne à 1 par jour.)*
30. **P3** Carte « souvenir » en fin de trimestre : tes progrès en une image à partager.
31. **P2** Confettis uniquement pour les vrais jalons (jamais pour une coche).
32. **P1** Une note qui monte déclenche une petite montée de la courbe, pas un message.
33. **P3** Combo : trois tâches de suite = un bonus visuel léger.
34. **P2** « Bravo » proportionné : plus la tâche est dure, plus l'animation est riche.
35. **P3** Écran de « fin de contrôle » avec victoire et questions (déjà : à habiller).

### D. Ada, la mascotte
36. **P1** Faire de l'arche d'Ada un personnage : deux yeux qui clignent (très simple, très reconnaissable).
37. **P2** États : repos, écoute (micro), réfléchit, content, fatigué (le soir).
38. **P2** Ada réagit au toucher (un petit sursaut), regarde le doigt.
39. **P2** Ada dort la nuit (21 h 30 → 7 h) : un « z » discret, cohérent avec le silence.
40. **P3** Ada qui « parle » avec un mouvement de forme (pas de bouche).
41. **P2** Animation d'entrée de l'app : l'arche de verre se pose sur l'accueil (ta proposition ; surtout utile sur Android).
42. **P3** Des variantes saisonnières (bonnet en hiver). *(Risque : enfantin.)*
43. **P2** Rive ou Lottie pour animer Ada, comme Duolingo. *(Dépendance externe à évaluer ; on peut commencer en CSS pur.)*

### E. Son et vibration
44. **P1** Cinq sons de base : toucher, validation, montée, erreur douce, ouverture de feuille. Très courts, très doux.
45. **P1** Son **désactivé par défaut**, activable en un geste. Jamais de son à l'ouverture.
46. **P2** Vibration sur Android à chaque validation (la vibration web n'existe pas sur iPhone ; je ne peux pas la promettre là).
47. **P2** Un « tic » sur les crans (sélecteur de matière, curseurs).
48. **P3** Une signature sonore de la marque : une note de deux tons. *(Besoin d'un vrai sound designer.)*
49. **P2** Sons différents selon la matière ? *(Je déconseille : trop.)*
50. **P2** Mode « Silence » automatique en classe (emploi du temps).

### F. Navigation
51. **P1** Retrouver une barre de navigation (dock) en verre, flottante, à glisser : Accueil, Cours, Tâches, Notes. *(Aujourd'hui, tout passe par le menu ☰ : c'est lent.)*
52. **P2** Dock avec la **loupe de réfraction** qui suit le doigt (le code existe déjà dans `lens.js`, port de la bibliothèque Kyant) : sur Android/Chrome seulement.
53. **P2** Glisser entre onglets au doigt, avec le contenu qui suit.
54. **P2** Appui long sur une carte : actions rapides (décaler, marquer fait).
55. **P2** « Tirer pour rafraîchir » personnalisé et discret.
56. **P3** Une pastille « séance en cours » flottante qui reste en bas pendant une révision.
57. **P2** Recherche partout (cours, devoirs, messages) accessible d'un geste.
58. **P2** Le champ « Dis-le à Ada » qui se réduit en bouton quand tu défiles, et revient quand tu remontes.
59. **P1** Suppression des coupures : chaque changement de page garde l'en-tête en place.
60. **P3** Mémoire de la position de défilement par page.

### G. Verre, lumière, matière
61. **P1** Choisir la matière finale (tu es sur le moiré) et la régler par défaut pour tout le monde.
62. **P2** Vraie réfraction sur Android/Chrome pour dock et boutons d'en-tête (réutilise `lens.js`).
63. **P2** Sur iPhone : un biseau plus travaillé et un reflet qui bouge doucement avec l'inclinaison.
64. **P2** Vraie dispersion visible sur les bords du verre (rouge/bleu décalés) : à calibrer pour ne pas faire « cheap ».
65. **P2** Reflets sur les barres de « Ta semaine » (ta question) : un éclat doux en haut de chaque barre. *(Je pense que oui, légèrement.)*
66. **P3** La lumière du fond suit l'heure.
67. **P2** Un liseré lumineux sur le bord haut des cartes au défilement (la lumière « glisse »).
68. **P3** Mode « focus » : tout s'assombrit autour de la carte active.
69. **P2** Réduire la transparence automatiquement si l'appareil est lent.
70. **P3** Moiré qui bouge à peine avec l'inclinaison (déjà : « glisse avec le défilement »).

### H. Couleur et typographie
71. **P1** Définir 3 niveaux de couleur : fond, surface, accent. Rien d'autre.
72. **P2** Chaque matière a sa teinte **et** son icône emoji (déjà commencé), partout.
73. **P2** Chiffres tabulaires (les chiffres ne « sautent » pas quand ils changent).
74. **P2** Grands titres qui se réduisent au défilement.
75. **P3** Une seconde teinte d'accent pour les récompenses (doré doux).
76. **P2** Un vrai mode « OLED noir pur » et un mode « jour » (à étudier).
77. **P3** Les boutons principaux avec un dégradé très léger tiré de l'accent. *(Tu avais demandé des boutons uniformes : à confirmer.)*

### I. Contenu intelligent
78. **P1** « Ton prochain pas » : une seule action mise en avant, déjà en place, à rendre plus belle.
79. **P2** Widgets sur l'écran d'accueil du téléphone (prochain cours, devoir du soir).
80. **P2** Notification « Activité en direct » pour le cours en cours (iPhone). *(Non faisable en simple PWA.)*
81. **P2** Briefing du matin en carte animée.
82. **P2** Bilan du dimanche en images (une carte par matière).
83. **P3** Prévision de charge : une phrase d'Ada quand la semaine est lourde.
84. **P3** Lien direct depuis un devoir vers les exercices du manuel (photos).

### J. Social et duel
85. **P2** Duel façon arène : deux avatars, barre de vie symbolique des points, entrée en glissant.
86. **P2** Résultat de duel avec confettis légers et rejouer en un geste.
87. **P3** Objectif de classe commun (barre collective).
88. **P3** Tableau d'amis sans classement public (déjà décidé : pas de classement).
89. **P3** Messages avec réactions animées.
90. **P3** Groupes d'étude avec un « sprint » partagé de 25 minutes.

### K. Confort et technique
91. **P1** Squelettes de chargement au lieu de vides.
92. **P1** Pré-chargement de la page suivante probable.
93. **P2** Hors ligne propre, avec message calme.
94. **P1** Test de performance sur un téléphone Android moyen à chaque version.
95. **P2** Respect strict de « réduire les animations ».
96. **P2** Zones tactiles d'au moins 44 px partout.
97. **P3** Mode paysage et tablette. *(Peu prioritaire.)*
98. **P2** Retour d'erreur doux (jamais rouge sur les notes).
99. **P2** Petits textes d'aide qui apparaissent une fois puis disparaissent.
100. **P3** Un écran « nouveautés » animé à chaque mise à jour importante.

## 6. Deuxième passage : est-ce la bonne solution ?

Je me suis posé trois questions sur ma propre liste.

- **« Trop de jeu ? »** Les idées 27, 29, 33 sont les plus risquées. Elles flirtent avec une mécanique de casino. Je les garde en **P2/P3** et je te les soumets séparément. Le reste récompense l'effort, c'est cohérent avec le produit.
- **« Est-ce que je construis du décor avant de réparer le socle ? »** Oui, c'est le piège. Le socle, ce sont les idées **1 à 5, 10, 51, 59, 91 et 94** : un vrai langage de mouvement, une navigation rapide (dock), des chargements propres et une mesure des performances. Sans ça, ajouter des récompenses fera « enjoliver un truc qui rame ».
- **« Quelle est la meilleure alternative à une centaine d'idées ? »** Ne pas en faire cent. Faire **un petit nombre d'éléments signatures** très soignés :
  1. la matière (moiré) ;
  2. Ada comme personnage vivant ;
  3. un moment de récompense unique et très beau (cocher / finir la journée) ;
  4. une navigation fluide avec un dock en verre.
  Le reste vient ensuite.

## 7. Ordre que je te propose

| Version | Contenu | Numéros |
|---|---|---|
| v182 | Langage de mouvement + animations jouées au bon moment + squelettes | 1-5, 3, 91 |
| v183 | Dock en verre (retour d'une barre de navigation) + pages sans coupure | 51, 59, 8 |
| v184 | La récompense signature : cocher et finir la journée (anneau, son optionnel, vibration Android) | 21, 22, 44, 45, 46 |
| v185 | Ada vivante (yeux, états) + entrée de l'app | 36, 37, 41 |
| v186 | Verre : réfraction sur Android, reflet des barres, matière par défaut | 52, 62, 65, 61 |
| v187 | Progression : barre qui accélère puis ralentit, chiffres qui se déroulent, anneau de journée | 11, 9, 15 |
| plus tard | Duel arène, séries hebdomadaires, coffre, widgets | 24-27, 85, 79 |

## 8. Décisions dont j'ai besoin

1. Tu valides l'ordre du §7, ou tu veux le changer ?
2. Dock en verre : tu le veux à la place du menu ☰, ou en plus ?
3. Sons : désactivés par défaut (ma recommandation) ou activés ?
4. Le « coffre de révision » (27) : on tente, ou c'est trop jeu ?
5. Quelle matière gardes-tu, avec quels réglages de moiré ?
6. Tu m'envoies des captures de Duolingo et de Clash Royale que tu aimes (je ne peux pas les faire moi-même) ?
7. Tu testes sur iPhone ou sur Android ? (Les effets de verre et de vibration n'existent pas de la même façon.)
