# Créer un motif

Un **motif** est une mesure. Tu le crées dans la moitié basse de l'écran.

## La grille

- Chaque **ligne** est une corde : l'aiguë en haut, la grave en bas. La lettre à gauche est la note jouée dans l'accord choisi.
- Chaque **colonne** est un seizième de mesure. Les colonnes **1, 5, 9 et 13** sont les quatre temps.

## Poser des notes et régler leur durée

Clique sur une case. Chaque clic suivant allonge la note :

![Les cinq durées possibles](images/durees.png)

| N° | Clics | Chiffre | Durée | En 4/4 |
|---|---|---|---|---|
| 1 | 1 | `1` | 1/16 | double croche |
| 2 | 2 | `4` | 4/16 | noire |
| 3 | 3 | `8` | 8/16 | blanche |
| 4 | 4 | `12` | 12/16 | blanche pointée |
| 5 | 5 | `16` | 16/16 | ronde, toute la mesure |

Un sixième clic revient à 1/16. Les cases plus claires montrent la note qui **sonne encore**. Une note s'arrête quand la même corde est rejouée. Les motifs insérés utilisent aussi d'autres durées, comme `2` (une croche).

| Geste | Résultat |
|---|---|
| **appui long** sur une case | efface la note |
| clic sur un **numéro de colonne** | remplit la colonne de noires (`4`), ou la vide |
| **corbeille** | efface toute la grille, après confirmation |

## Les cordes non jouées

![Deux cordes marquées d'une croix](images/corde-muette.png)

Une corde marquée **×** (1) ne fait pas partie de l'accord. Une note placée dessus ne sonne pas.

## Plusieurs accords dans la mesure

La ligne **Accords**, au-dessus de la grille, a une case par temps.

![Une mesure avec D puis B7](images/plusieurs-accords.png)

1. Clique sur le **+** d'un temps pour y commencer un nouvel accord.
2. Clique sur un accord de la ligne pour le modifier : choisis ensuite sa tonique et son type comme d'habitude.
3. Clique sur la **×** pour supprimer ce changement : l'accord précédent dure alors jusqu'au suivant.

Tu peux avoir **jusqu'à un accord par temps**, donc 4 en 4/4 et 3 en 3/4. La partie de la grille qui n'appartient pas à l'accord sélectionné est assombrie.

## 4/4 ou 3/4

![Une mesure à trois temps, de 12 colonnes](images/trois-quatre.png)

En **3/4**, la mesure a 12 colonnes au lieu de 16. Les notes et les accords au-delà sont retirés. Un morceau peut mélanger des mesures à 3 et à 4 temps.

Si le morceau n'est pas dans la mesure choisie, l'application demande ce qu'il faut changer :

- **Tout le morceau, en gardant toutes les notes** : seules les barres de mesure bougent. C'est le bon choix pour un MIDI importé dans la mauvaise mesure ;
- **Chaque mesure, sans son 4e temps** (ou **avec un temps de silence en plus**) : le nombre de mesures ne change pas ;
- **Seulement le motif en cours** : le morceau reste comme il est.

Quand tu modifies une mesure du morceau, seule cette mesure change.

## Remplir la grille d'un coup

**Insérer** propose 27 arpèges et rythmes : voir [Arpèges et rythmes](Arpèges-et-rythmes).

## Écouter

- **▶** joue le motif en boucle, au tempo du morceau.
- **Accord** joue toutes les cordes ensemble.
- **Arpège** les joue une par une.

## Enregistrer le motif

1. Donne-lui un **nom** avec le champ **Motif**.
2. Choisis l'**instrument**.
3. Clique sur la **disquette**.

> La grille en cours n'est **pas** gardée tant que tu n'as pas cliqué sur la disquette (ou sur ✓ pour un motif ou une mesure en cours de modification).

## La liste des motifs

![La liste des motifs, numérotée](images/motifs.png)

1. **Clic sur le motif** : l'ajoute à la fin du morceau.
2. **Modifier** : le recharge dans l'éditeur.
3. **Dupliquer** : crée une copie juste en dessous, pratique pour une variante.
4. **Supprimer** : le retire de la liste, après confirmation.

Après **Modifier**, le badge **Motif 3** rappelle ce que tu modifies et la disquette devient **✓** : un clic **remplace** le motif. La **×** du badge arrête la modification : la disquette crée alors un nouveau motif. Pour garder l'ancien, utilise d'abord **Dupliquer**.

**✓** remplace aussi les mesures du morceau **identiques à ce motif**. Une mesure que tu as modifiée à part garde tes changements. Supprimer un motif ne retire pas ses mesures du morceau.

---
Suite : [Arpèges et rythmes](Arpèges-et-rythmes) · [Construire un morceau](Construire-un-morceau)
