---
title: ROADMAP retro-file
tags: [retro-file, roadmap, python, textual]
date: 2026-09-23
---

# retro-file — la roadmap complète

> Méthode, outils et normes : [[07 Sandbox/(C) METHODE — construire une app]]
> Labo : [[07 Sandbox/04 retro-file/(C) SANDBOX 04 retro-file|04 retro-file]] · Projet : [[03 Projects/05 retro-file/CLAUDE|05 retro-file]]

## Ce qu'on construit

Un explorateur de fichiers en TUI au look rétro. Trois grandes familles existent — **à choisir
en phase 0**, parce que tout l'écran en dépend :

| Modèle | À quoi ça ressemble | Références à essayer |
|---|---|---|
| **Deux panneaux** (le vrai rétro, 1986) | deux listes côte à côte, on copie de l'une vers l'autre ; barre de touches F1-F10 en bas | Norton Commander, `mc` (`sudo dnf install mc`) |
| **Colonnes** | parent · dossier courant · aperçu, façon vim | `ranger`, `yazi` |
| **Une liste + aperçu** | le plus simple | `nnn` |

*Par défaut dans cette roadmap : deux panneaux* (c'est le plus « rétro », et copier/déplacer y est
le plus naturel). Les phases 1 à 3 sont identiques quel que soit le choix.

**Le point le plus important de tout le projet :** un explorateur **touche à tes vrais fichiers**.
Une erreur dans « déplacer » ou « supprimer » détruit des données. D'où deux règles :
- **on ne teste jamais sur ton dossier personnel** : tous les essais se font dans un dossier
  bac à sable créé exprès (`~/retro-essais/`, rempli de faux fichiers par un script) ;
- **supprimer = mettre à la corbeille**, jamais effacer (`send2trash`).

---

## Vue d'ensemble — 11 phases

| # | Phase | Tu obtiens | Notions nouvelles | Durée |
|---|---|---|---|---|
| 0 | L'atelier + le choix du modèle | venv, git, bac à sable de faux fichiers | venv, git, `pathlib` | 1-2 séances |
| 1 | Lister un dossier | la liste triée, dossiers d'abord, tailles | `pathlib`, tri, formatage | 2-3 jours |
| 2 | Naviguer (terminal) | entrer / remonter dans les dossiers | boucle, état « dossier courant » | 2-3 jours |
| 3 | Première interface | Textual : une liste qu'on parcourt au clavier | App, widgets, `DataTable` | 1 semaine |
| 4 | Les deux panneaux | gauche / droite, `Tab` pour changer | mise en page, focus | 3-5 jours |
| 5 | L'aperçu | voir le contenu d'un fichier texte / image | lecture de fichiers, `rich.syntax` | 3-5 jours |
| 6 | Les opérations | copier, déplacer, renommer, nouveau dossier, corbeille | `shutil`, fenêtres modales, erreurs | 1-2 semaines |
| 7 | Sélection multiple | marquer plusieurs fichiers, agir sur tous | ensembles (`set`) | 3-5 jours |
| 8 | Chercher, filtrer, trier | filtre en direct, fichiers cachés, modes de tri | chaînes, `fnmatch` | 3-5 jours |
| 9 | Ouvrir, favoris, historique | ouvrir avec la bonne appli, marque-pages | `xdg-open`, JSON | 3-5 jours |
| 10 | Le look rétro | palette, cadres, barre de touches, thèmes | `.tcss`, thèmes | 1 semaine |
| 11 | Finitions | réglages, tests, README | config TOML, tests | 1 semaine |

Total : **~2 mois**. Utilisable pour naviguer dès la phase 3.

---

## Phase 0 — L'atelier et le choix (1-2 séances)
1. Essayer `mc`, `ranger` ou `yazi` 10 minutes chacun. Choisir le modèle, le noter dans
   `00 Idées & conception/`.
2. Venv + `pip install textual ruff` + `git init` (METHODE §3).
3. **Le bac à sable** : un script `essais/creer_bac.py` qui fabrique `~/retro-essais/` avec 3
   dossiers, 20 faux fichiers (textes, un faux `.png`, un fichier caché `.secret`, un gros
   fichier). On peut le relancer pour tout remettre à neuf.

**C'est fini quand :** le bac à sable se recrée en une commande.

## Phase 1 — Lister un dossier (2-3 jours)
1. `Path("~/retro-essais").expanduser().iterdir()` → afficher chaque nom.
2. **Dossiers d'abord**, puis fichiers, chacun trié par nom (`sorted(…, key=…)`).
3. Afficher la **taille lisible** (`1.2 Mo`) — fonction pure `taille_lisible(octets)` → premier
   test pytest.
4. La **date de modification** (`stat().st_mtime` → `datetime`).
5. Cacher les fichiers qui commencent par `.`.
6. Une `dataclass Entree(nom, chemin, est_dossier, taille, date)`.

## Phase 2 — Naviguer dans le terminal (2-3 jours)
1. Un « dossier courant » qu'on garde dans une variable.
2. Taper un numéro → on entre dans le dossier ; `..` → on remonte (`chemin.parent`).
3. Gérer les erreurs : dossier sans permission (`PermissionError`), dossier supprimé entre-temps.

## Phase 3 — Première interface (1 semaine)
1. Paquet `retro_file/` : `app.py`, `modele.py` (Entree), `systeme.py` (tout ce qui touche au
   disque). **L'interface ne touche jamais le disque directement** : elle passe par `systeme.py`.
2. Un `DataTable` : nom, taille, date. `j`/`k`, `↑`/`↓` pour bouger.
3. `Entrée` / `l` entre dans un dossier ; `Retour arrière` / `h` remonte. Le curseur revient sur
   le dossier d'où on vient (détail qui change tout).
4. Le chemin courant affiché en haut ; `q` quitte.
5. Lanceur `~/.local/bin/retro-file`.

## Phase 4 — Les deux panneaux (3-5 jours)
1. Deux `DataTable` côte à côte ; `Tab` change de panneau actif (surligné).
2. Chaque panneau a son propre dossier courant → un objet `Panneau` par côté.
3. Une barre d'état en bas : nombre de fichiers, taille totale, espace libre du disque
   (`shutil.disk_usage`).

## Phase 5 — L'aperçu (3-5 jours)
1. `F3` (ou `espace`) : aperçu du fichier sous le curseur.
2. Texte : `rich.syntax.Syntax` colore le code selon l'extension.
3. Image : `textual-image` (Sixel, comme la pochette de pine).
4. Fichier binaire ou énorme : « aperçu impossible », jamais de plantage. Ne lire que les
   premiers 64 Ko (ta RAM).

## Phase 6 — Les opérations (1-2 semaines — le cœur)
Chacune dans `systeme.py`, chacune testée **d'abord** dans le bac à sable :
| Touche (style Norton) | Action | Outil Python |
|---|---|---|
| `F5` | copier vers l'autre panneau | `shutil.copy2`, `shutil.copytree` |
| `F6` | déplacer / renommer | `shutil.move`, `Path.rename` |
| `F7` | nouveau dossier | `Path.mkdir` |
| `F8` | mettre à la corbeille | `send2trash` (`pip install send2trash`) |
1. Chaque opération demande **confirmation** dans une fenêtre modale (`ModalScreen`).
2. **Conflit** : le fichier existe déjà → demander (remplacer / renommer / annuler).
3. **Gros fichiers** : copie dans un worker avec une barre de progression.
4. Rafraîchir les deux panneaux après chaque opération.
5. Tests pytest sur un dossier temporaire (`tmp_path` de pytest) : copier, déplacer, conflit.

## Phase 7 — Sélection multiple (3-5 jours)
1. `Insert` / `espace` marque un fichier (en couleur) ; `*` inverse la sélection.
2. Les opérations de la phase 6 agissent sur toute la sélection.

## Phase 8 — Chercher, filtrer, trier (3-5 jours)
1. `/` : filtre en direct (la liste se réduit pendant qu'on tape).
2. `.` : afficher / cacher les fichiers cachés.
3. Tri par nom / taille / date / extension, croissant / décroissant.
4. Recherche récursive (dans les sous-dossiers) dans un worker.

## Phase 9 — Ouvrir, favoris, historique (3-5 jours)
1. `Entrée` sur un fichier : l'ouvrir avec son appli (`xdg-open`, via `subprocess.Popen`,
   détaché).
2. Marque-pages : `m` + lettre enregistre le dossier, `'` + lettre y saute (façon vim — tu aimes
   les touches successives). Sauvegardés dans `~/.local/share/retro-file/`.
3. Historique des dossiers visités, `Alt+←` pour revenir.

## Phase 10 — Le look rétro (1 semaine)
1. La palette : bleu Norton (`#0000AA`), cyan, jaune, blanc — ou un thème ambre / vert
   phosphore. Plusieurs thèmes, `t` pour changer.
2. Cadres doubles `╔═╗`, barre de touches `1Aide 2Menu 3Voir … 10Quitter` en bas.
3. Titre en ASCII art au démarrage (optionnel).
**Pas avant la phase 10.** Le look est la récompense, pas le point de départ.

## Phase 11 — Finitions (1 semaine)
1. Réglages dans `~/.config/retro-file/config.toml` (module `tomllib`, déjà dans Python) :
   thème, fichiers cachés, dossier de départ.
2. Tests sur toutes les fonctions de `systeme.py`.
3. README. → `v1.0.0`.

## Plus tard
- Archives (ouvrir un `.zip` comme un dossier) · droits des fichiers (`chmod`) · deux onglets par
  panneau · envoyer vers le labo SEC_BRAIN
