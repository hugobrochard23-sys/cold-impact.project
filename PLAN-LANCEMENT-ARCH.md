# Arch : plan de lancement avec deadlines (écrit le 17 décembre 2026)

Principe retenu : **la date est fixe, le contenu bouge.** Si un lot prend du retard, on retire des fonctions, on ne repousse pas la date (méthode « time-box » : on fixe un temps, pas une liste de fonctions).

## 1. Le constat honnête

« Avant la fin de l'année », c'est **14 jours**, dont **12 de vacances scolaires** (Noël : samedi 19 décembre → lundi 4 janvier, mêmes dates pour toutes les zones).

- Tout lancer en 14 jours (boutiques + paiement + créateurs + vidéos publiées) : **non réaliste** sans bâcler.
- Être **prêt à pitcher** le 31 décembre (appli solide, offre claire, premiers créateurs contactés) : **réaliste**.
- Date de lancement public visée : **lundi 18 janvier 2027**, parce que c'est **l'ouverture de Parcoursup** (inscriptions et vœux ; fermeture des vœux le 11 mars). La carte des formations ouvre aujourd'hui, 17 décembre. Arch a un Parcoursup guidé : c'est le meilleur argument de vente des 8 prochaines semaines, pour les terminales et leurs parents.

| Date | Événement | Source |
|---|---|---|
| 17 déc. 2026 | Ouverture de la carte des formations Parcoursup 2027 | [Onisep](https://www.onisep.fr/orientation/l-enseignement-superieur/parcoursup-2027/parcoursup-2027-calendrier-et-etapes-de-la-procedure) |
| 19 déc. → 4 janv. | Vacances de Noël (lycéens disponibles, créateurs moins réactifs) | [L'Étudiant](https://www.letudiant.fr/lifestyle/calendrier-scolaire-2026-2027-quand-auront-lieu-les-vacances-de-noel-cette-annee.html) |
| 18 janv. 2027 | Ouverture des inscriptions et vœux Parcoursup | Onisep (certaines sources disent le 19 : à confirmer sur parcoursup.gouv.fr) |
| 11 mars 2027 | Dernier jour pour formuler les vœux | Onisep |

## 2. Définition de « prêt à vendre » (critères mesurables)

On ne dit pas « prêt » au feeling. Go/No-Go le **30 décembre** sur cette liste :

1. **Un élève qui ne connaît pas l'app** crée un compte, voit son accueil et comprend à quoi ça sert **en moins de 3 minutes, sans aide** (test avec 3 personnes extérieures).
2. **Zéro blocage** sur : inscription, connexion, mot de passe oublié, ajout d'un devoir, d'une note, d'un cours, première discussion avec Ada.
3. **Page vide = jamais vide** : week-end, compte neuf, pas de Pronote : chaque écran a un état « premier jour » utile.
4. **Ada** : plafonds resserrés, clé Gemini payante en place, réponse en moins de ~5 s dans 9 cas sur 10, aucune réponse dangereuse sur 20 questions-pièges (mal-être, triche, orientation).
5. **Parcoursup** : parcours complet de bout en bout sans erreur (questions → pistes → fiche → vœux).
6. **Mode clair** (celui qu'on veut par défaut) et mode sombre : aucun texte invisible, aucun bouton illisible sur les 8 écrans principaux.
7. **Légal** : politique de confidentialité, CGU, mentions légales, suppression de compte, consentement parental pour les moins de 15 ans, mention du fournisseur d'IA.
8. **Mesure** : on sait compter inscriptions, élèves encore actifs à J3 et J7, messages à Ada, par code créateur.
9. **Support** : une adresse, une FAQ de 10 questions, un bouton « signaler un problème ».

## 3. Les variables à cadrer (et ma position par défaut)

| Question | Pourquoi c'est critique | Position par défaut |
|---|---|---|
| Que veut dire « payé selon les abonnés » : abonnés **payants**, ou **inscrits** ? | Change tout le modèle et la marge | Voir §5 : payer à l'abonné payant, jamais à l'inscrit |
| Y a-t-il un paiement dans l'app le 18 janvier ? | Play Billing / Stripe + CGV = 4 à 6 jours et un risque de refus de la boutique | **Non** : bêta gratuite limitée, Arch Plus en liste d'attente, paywall début février |
| iPhone ? | Beaucoup de lycéens ont un iPhone (part exacte à vérifier) ; pas d'app App Store pour l'instant | Au lancement : la **PWA** (Safari → « Sur l'écran d'accueil ») via une page de lien unique ; App Store après, si la demande le justifie |
| Play Store : quand ? | Test fermé de 14 jours avec 12 testeurs avant la production | Demander la production dès que les 14 jours sont écoulés (≈ fin décembre) ; en ligne début/mi-janvier selon la revue Google |
| Qui contacter en premier ? | Les gros créateurs répondent peu, surtout à Noël | **Micro-créateurs** (5 k à 50 k abonnés, niche lycée/études/orga/Parcoursup) : plus de réponses, meilleur prix |
| Pronote | Connexion non officielle : peut casser ou poser problème juridique | À ne pas mettre en avant ; l'app doit être utile **sans** Pronote (saisie manuelle + photo) |
| Coût de l'IA quand ça marche | Un succès viral peut coûter cher | Plafonds, compte-limite de dépense chez Google, liste d'attente en cas de débordement |
| Statut de l'entreprise | Pour payer des créateurs (facture, contrat) et vendre | Question pour toi : micro-entreprise ? association ? rien encore ? |

## 4. Charges (estimation de travail, à ajuster)

Estimations en jours de travail de ma part ; « Hugo » = tâches qui ne peuvent pas se faire sans toi (comptes, décisions, contacts).

| Lot | Contenu | Charge | Qui | Fini le |
|---|---|---|---|---|
| **0. Décisions** | Les 8 réponses du §9 ; gel du périmètre | 1 h | Hugo | 18 déc. |
| **A. Premier jour d'un élève** | Inscription fluide, états vides, écran de bienvenue, week-end, sans Pronote | 2 j | Claude | 22 déc. |
| **B. Pages à finir (budget plafonné)** | Notes, Réviser (presque vide), Parcoursup (menu déroulant, swipe visible, « Pour toi »), Menu/Réglages, mode clair partout | 3 j | Claude | 24 déc. |
| **C. Fiabilité et coût** | Parcours testés de bout en bout, plafonds Ada, clé Gemini payante, limite de dépense, test de charge | 1,5 j | Claude + Hugo (carte bancaire) | 24 déc. |
| **D. Attribution créateurs** | Lien/code par créateur, compteur d'inscrits / actifs / payants, mini tableau de bord | 1,5 j | Claude | 27 déc. |
| **E. Légal et confiance** | CGU, mentions, contrat créateur type, signalement, mention IA, vérification du consentement parental | 1 j + relecture Hugo | Claude + Hugo | 27 déc. |
| **F. Mesure** | Événements : inscription, J1/J3/J7, messages à Ada, Parcoursup démarré | 1 j | Claude | 27 déc. |
| **G. Page de lancement** | Une page (promesse, 3 captures, bouton d'installation Android/iPhone/PC, FAQ) | 1,5 j | Claude | 28 déc. |
| **H. Contenus créateurs** | Démo vidéo 40 s, kit créateur (1 page), 3 angles de vidéo, dossier de presse | 2 j | Claude (textes, visuels) + Hugo (voix/vidéo) | 29 déc. |
| **I. Prospection** | Liste de 40 créateurs en 3 niveaux, 15 médias, scripts de messages | 1 j | Claude prépare, **Hugo envoie** | 29 déc. |
| **J. Play Store** | Demande de production, fiche finalisée | 0,5 j | Hugo + Claude | dès J14 du test |

Total ≈ 15 jours de travail Claude, sur 12 jours calendaires. **C'est trop** : d'où la règle du §7 (on coupe dans B et H, jamais dans A, C, D, E).

## 5. Économie : ce qu'il faut savoir avant de promettre de l'argent à un créateur

Chiffres de l'étude du 8 décembre (estimations, à confirmer) :
- Arch Plus : 4,99 €/mois ou 39,99 €/an. Après la boutique (15 à 30 %) il reste 3,5 à 4,2 €.
- Ada coûte ≈ 0,5 $/mois par élève gratuit actif, ≈ 2,7 $/mois par abonné régulier.
- Un abonné rapporte donc ≈ 2 € net (après boutique et IA), avant toute part créateur.

Conséquences :
1. **Il faut environ 1 abonné pour 4 à 5 élèves gratuits actifs** pour ne pas perdre d'argent. Une conversion de 20 % n'est pas réaliste. Donc le gratuit doit coûter beaucoup moins : plafond d'environ 3 messages par jour, pas de leçons générées dans le gratuit, **ou** un nombre de places limité au lancement.
2. **Ne jamais payer un créateur à l'inscrit.** Chaque inscrit gratuit nous coûte. Payer à l'**abonné payant** : une part du revenu (ordre de grandeur à tester : 20 à 30 % de l'abonnement net pendant 12 mois), avec un **minimum garanti modeste** pour les créateurs qui hésitent.
3. Le paiement à l'abonné suppose un **paiement dans l'app**. Si le paywall n'est pas prêt au 18 janvier, l'offre de départ est : un **forfait fixe** pour quelques micro-créateurs (petit montant, payé après publication) + **le bonus à l'abonné payant plus tard**, noir sur blanc dans le contrat.
4. Plafond de dépense IA obligatoire (alerte à 50 % du budget mensuel, coupure à 100 %).

## 6. Calendrier

| Date | Objectif | Livrable vérifiable |
|---|---|---|
| **Jeu 17 déc.** | Ce plan, gel du périmètre | Réponses aux 8 questions |
| **Ven 18 → Mar 22** | Sprint produit : lots A, B (début), C | Parcours « premier jour » testé sans aide |
| **Mer 23 → Jeu 24** | Fin des pages (lot B) ; **gel des fonctions le 24 au soir** | Plus de refonte visuelle après |
| **Ven 25 (Noël)** | Repos / relecture légale par Hugo | CGU relues |
| **Sam 26 → Dim 27** | Lots D, E, F | Lien créateur de test compte bien, mesures visibles |
| **Lun 28** | Lot G (page de lancement) | Page en ligne |
| **Mar 29** | Lots H et I terminés ; **premiers messages à 10 micro-créateurs** | 10 messages envoyés |
| **Mer 30** | **Go / No-Go** (liste §2) | Oui / Non écrit |
| **Jeu 31** | 20 créateurs supplémentaires contactés ; demande Play production si J14 passé | 30 contacts au total |
| **1 → 4 janv.** | Relances douces ; accès bêta aux créateurs qui répondent | ≥ 5 réponses |
| **Lun 4 janv.** | Rentrée : envoi aux médias (Parcoursup 2027, angle « l'appli qui organise le lycée ») | 15 envois |
| **5 → 15 janv.** | Créateurs testent, tournent ; corrections rapides | ≥ 3 vidéos prévues |
| **Lun 11 → Dim 17** | Publication des vidéos (semaine d'avant Parcoursup) | ≥ 2 vidéos en ligne |
| **Lun 18 janv.** | **Lancement public** : ouverture Parcoursup | Page + Play (si approuvé) + PWA |
| **18 → 31 janv.** | Mesure : activation, J7, coût IA par élève ; décision paywall | Rapport d'une page |
| **Début février** | Arch Plus payant, bonus créateurs à l'abonné | Paiement en ligne |

## 7. Règles contre la stagnation

1. **Gel des fonctions le 24 décembre.** Après : correction de bugs uniquement.
2. **Budget de finition** par page : une passe de développement, une passe de retour de Hugo, une passe de correction. Pas de troisième refonte d'une même page avant le lancement.
3. **Définition de « fini »** pour une page : elle passe les critères 1, 3 et 6 du §2. On ne cherche pas la perfection visuelle avant d'avoir des utilisateurs.
4. **Une journée par semaine « business » sans toucher au code** (créateurs, légal, page).
5. Retours de Hugo **en moins de 24 h** sur les captures ; sinon la décision par défaut s'applique.
6. **Point de 10 minutes chaque soir** : fait / pas fait / bloqué.
7. Ce qu'on coupe en premier si on déborde : refonte de pages secondaires → démo vidéo longue → page de lancement détaillée. Ce qu'on ne coupe pas : A, C, D, E.
8. Pré-mortem : si le 18 janvier est un échec, c'est probablement parce que (a) l'appli plante au premier jour, (b) personne ne répond aux créateurs, (c) l'IA coûte trop cher, (d) iPhone non couvert. Chacun a un lot ci-dessus.

## 8. Risques et plans B

| Risque | Plan B |
|---|---|
| Google refuse ou retarde la production | Lancer avec la PWA (Android + iPhone + PC) ; Play suit |
| Les créateurs ne répondent pas à Noël | Relancer le 4 janvier ; démarrer par 10 petits comptes (Parcoursup, prépas, TikTok études) ; offrir l'accès aux profs/étudiants relais |
| Succès trop rapide, coûts IA qui explosent | Liste d'attente automatique + coupure du plafond d'Ada |
| Pronote bloque les connexions | L'appli reste utile en saisie manuelle et par photo |
| Retard produit | On repousse **la prospection de 3 jours**, pas la date de lancement ; on retire des pages secondaires |
| Création du paiement trop longue | Lancer gratuit en bêta, paywall en février |

## 9. Questions qui n'ont de réponse que chez toi

1. « Payé en fonction du nombre d'abonnés » : abonnés **payants**, ou inscrits ? (je recommande payants)
2. Le paiement est-il obligatoire au 18 janvier, ou accepte-t-on une bêta gratuite et un paywall en février ?
3. Quel est ton statut pour facturer et payer des créateurs (micro-entreprise, association, rien) ?
4. Date exacte de départ du test fermé Play (pour calculer le jour où on peut demander la production).
5. Qui filme la démo (toi, un ami, ou captures d'écran animées seulement) ?
6. Combien d'heures par jour peux-tu me consacrer du 18 au 31 décembre (retours, comptes, envois de messages) ?
7. Budget : combien peux-tu mettre pour les créateurs et pour l'IA par mois ?
8. L'iPhone est-il indispensable le 18 janvier, ou la PWA suffit pour commencer ?
