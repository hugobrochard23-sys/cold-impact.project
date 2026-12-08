# Arch : coût d'Ada, concurrents, prix proposé (8 décembre 2026)

## 1. Ce que coûte Ada (Gemini 3.5 Flash-Lite)
Tarif public relevé : environ 0,30 $ / million de jetons lus et 2,50 $ / million écrits (agrégateurs ; la page officielle n'a pas pu être lue : à confirmer sur ai.google.dev/gemini-api/docs/pricing).

| Action | Jetons (estimation) | Coût |
|---|---|---|
| 1 message à Ada | ~3 300 lus + ~250 écrits | ~0,0016 $ |
| 1 leçon / plan / fiche | ~2 000 lus + ~3 000 écrits | ~0,008 $ |

| Profil | Par jour | Par mois |
|---|---|---|
| Gratuit, utilisation normale (6 messages + 1 leçon) | ~0,018 $ | ~0,5 $ |
| Plus, utilisateur régulier (25 messages + 6 leçons) | ~0,09 $ | ~2,7 $ |
| Gratuit, plafond atteint (10 messages + 30 leçons) | ~0,26 $ | ~8 $ (à resserrer) |
| Plus, plafond actuel atteint (200 messages + 300 leçons) | ~2,7 $ | ~80 $ (abus, à resserrer) |

Risque réel : les plafonds « leçons » (30/jour gratuit, 300/jour Plus) sont trop hauts. Proposition : gratuit 10 messages + 5 leçons ; Plus 80 messages + 40 leçons.

## 2. Concurrents (prix relevés, à vérifier sur leurs sites)
| Service | Prix relevé | Ce qu'il fait |
|---|---|---|
| Kartable Premium | 13,99 €/mois ou 109,99 €/an | cours et exercices corrigés |
| digiSchool Éducation | 9,99 €/mois, 29,99 €/an (solo) ; Pass 94,99 €/an | annales, cours |
| Quizlet Plus | 44,99 €/an (7,99 $/mois US) | cartes de révision |
| Brainly Plus | ~2 $/mois (US) | réponses entre élèves |
Gauth, Studdy, Pronote : aucun prix fiable trouvé.

Constat : les concurrents vendent du CONTENU (cours, annales, cartes). Personne ne vend « l'organisation de l'élève + une IA qui connaît ses cours, ses notes et son planning ». C'est la place d'Arch.

## 3. Prix proposé
- **Arch (gratuit)** : Aujourd'hui, Planning, Notes, Mes cours, 10 messages à Ada par jour. Sert à faire adopter.
- **Arch Plus : 4,99 €/mois ou 39,99 €/an** (3,33 €/mois) : Ada étendue, leçons, quiz, appel du soir, Parcoursup guidé.
- Marge : coût ~1 à 3 $/mois pour un élève régulier ; après commission des boutiques (15 à 30 %) il reste ~3,5 à 4,2 € par mois : marge saine, à condition de resserrer les plafonds.
- Moins cher que Kartable (13,99 €) et digiSchool (9,99 €), et on ne vend pas la même chose.
- Option plus tard : offre famille (2 enfants, 7,99 €/mois), le parent paie.

## 4. À décider
1. Valider 4,99 €/mois et 39,99 €/an.
2. Resserrer les plafonds (je le fais en une ligne dans gate.ts).
3. Gemini payant (carte bancaire dans AI Studio) avant le lancement : le palier gratuit est limité et réservé aux tests.
