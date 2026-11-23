# Fichiers et exports

![Les boutons de fichiers et le menu Exporter, numérotés](images/fichiers.png)

| N° | Bouton | Rôle |
|---|---|---|
| 1 | **Nouveau** | efface les motifs et le morceau, après confirmation |
| 2 | **Ouvrir** | ouvre un morceau, ou importe un fichier MIDI |
| 3 | **Enregistrer** | crée un fichier de morceau |
| 4 | **Exporter** | ouvre le menu d'export |
| 5 | **Audio WAV** | le son, avec tous les instruments |
| 6 | **MIDI** | les notes, pour un autre logiciel |

## Enregistrer et ouvrir

**Enregistrer** crée un fichier `.songtrainer.json` au nom du morceau. Il contient les motifs, les mesures, le titre, le tempo, l'accompagnement et la boucle. La fenêtre Progression n'y est pas : ajoute-la au morceau avant.

**Ouvrir** recharge ce fichier. Il **remplace** le travail en cours, après confirmation s'il y en a un.

Ce fichier se partage par e-mail ou par message : l'autre personne l'ouvre dans son Song Trainer. Les anciens fichiers `.arranger.json` s'ouvrent aussi.

> Song Trainer garde ton travail d'une ouverture à l'autre, mais un seul morceau à la fois. Enregistre un fichier par morceau.

## Exporter en WAV

Crée un fichier audio stéréo de **tout le morceau**, avec l'accompagnement allumé. Deux secondes sont ajoutées à la fin pour laisser sonner les dernières notes. Pendant le calcul, le bouton affiche **Export WAV…**.

## Exporter en MIDI

Crée un fichier `.mid` de tout le morceau, à ouvrir dans GarageBand, Logic ou un autre logiciel. Les sons dépendent alors de ce logiciel.

## Importer un fichier MIDI

1. Clique sur **Ouvrir** et choisis un fichier `.mid`.
2. Si le fichier a plusieurs pistes, coche celles à convertir.
3. Confirme : Song Trainer affiche le nombre de mesures, de motifs et le tempo.

![Le choix des pistes à importer](images/import-midi.png)

Song Trainer **devine les accords** mesure par mesure, crée les motifs et construit le morceau.

Conseils et limites :
- Garde les pistes d'**accompagnement** (guitare, piano, basse). Une mélodie ou un solo peut fausser les accords.
- La batterie du fichier n'est pas importée.
- Un seul tempo est gardé : le plus présent.
- Les mesures plus longues que 4/4 sont découpées.
- Le résultat est une **bonne base à corriger**, pas une transcription exacte.

---
Suite : [Raccourcis et gestes](Raccourcis-et-gestes)
