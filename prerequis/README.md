# Polycopié de prérequis

Six unités progressives, de la valeur actuelle d'un flux certain au contrat d'assurance
(`U1-…tex` à `U6-…tex`), réunies par `main.tex` ; mise en forme commune dans `preambule.tex`.
Déposé comme `poly_SAFiR.zip`, décompressé ici pour que chaque modification se lise dans git.

| Commande | Produit |
|---|---|
| `make pdf` (depuis la racine) | `prerequis.pdf` (version étudiant) et `prerequis-corrige.pdf` ; `fiches.pdf` et `fiches-corrige.pdf` |
| `./build-unites.sh` (depuis ce dossier) | un PDF par unité, versions étudiant et corrigée, dans `unites/` |

La version corrigée s'obtient en définissant `\Corrige` avant la compilation
(`latexmk -pdf -jobname=prerequis-corrige -usepretex='\def\Corrige{}' main.tex`) ; `main.tex` donne
la version étudiant par défaut. Sur le site, la page `index.qmd` publie la version étudiant, et la
version corrigée quand elle passe en `corriges: true`.

## Fiches de synthèse

`fiches.tex` : une fiche par unité, à distribuer en séance. Chacune reprend l'essentiel de l'unité
(formules, réflexes, pièges), un vrai-ou-faux de cinq minutes et deux ou trois exercices qui
complètent ceux du polycopié sans les répéter ; ★ marque un exercice astucieux (piège, lecture
inverse, paradoxe). Mêmes notations et même préambule que le polycopié ; même mécanisme
étudiant / corrigé (`\Corrige`).

- Version étudiant : chaque fiche tient sur deux pages et commence sur une page impaire, pour
  s'imprimer en une feuille recto verso. Garder cette contrainte en ajoutant du contenu
  (`make pdf`, puis vérifier le nombre de pages de `fiches.pdf` : 12).
- Ajouter un exercice ou une référence : le mode d'emploi est en tête de `fiches.tex` ; chaque
  fiche se termine par une boîte « Pour aller plus loin » où ajouter des références.
- Sources : chaque référence ou donnée datée des fiches renvoie, en commentaire `% Source : …`, au
  support déposé d'où elle vient ; rien d'autre ne s'imprime (`CLAUDE.md`, « Sources »).
- Tous les chiffres des corrigés ont été vérifiés par calcul ; en modifier un, c'est revoir ceux
  qui en dépendent dans le même exercice.

