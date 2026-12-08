---
title: DOSSIERS DU PROJET — à quoi ils servent
tags: [projet, organisation]
---

# Les dossiers de ce projet — à quoi ils servent

Tous les projets de `03 Projects/` partagent les mêmes dossiers **de suivi**. Leurs numéros
changent d'un projet à l'autre (ils viennent après les dossiers propres au projet), mais leur
nom et leur rôle sont toujours les mêmes. Les autres dossiers dépendent du type de projet et sont
décrits dans le `CLAUDE.md`.

## Les fichiers à la racine

| Fichier | À quoi il sert | Qui l'écrit |
|---|---|---|
| `CLAUDE.md` | **La tour de contrôle** : ce qu'est le projet, ce que « fini » veut dire (*shipped*), le lien vers son labo, l'état actuel (*Current Status*). Claude le lit en premier à chaque session. | Claude, avec ton accord |
| `COMMANDS.md` | L'aide-mémoire : les commandes et les skills utiles dans ce projet. | Claude |
| `(C) DOSSIERS DU PROJET — …` | Cette fiche. | Claude |

## Les dossiers de suivi

### System
Ce qui fait **tourner** le projet sans en être le contenu : scripts, lanceurs, fichiers de
configuration, automatisations.
*Exemples :* le lanceur `~/.local/bin/pine` (une copie), un script qui prépare un dossier d'essai,
un fichier de réglages.
*Question à se poser :* « est-ce un outil qui sert à faire le projet ? » → System.

### Skills
Les **façons de faire** qu'on répète dans ce projet, écrites en markdown, étape par étape.
Ce ne sont pas des programmes : ce sont des procédures, qu'on suit soi-même ou que Claude suit.
*Exemples :* « comment publier une nouvelle version », « comment ajouter une source à break ».
*Question à se poser :* « est-ce que je referai ça, et est-ce que j'oublierai comment ? » → Skills.

### Attachments
Les **pièces jointes** : images, captures d'écran, PDF, maquettes exportées, fichiers reçus.
Tout ce qui n'est pas du texte écrit pour le projet.
*Exemples :* une capture de l'interface, un logo, une doc en PDF.
*Question à se poser :* « est-ce un fichier que je n'ai pas écrit en markdown ? » → Attachments.

### Iteration Logs
**Ce qu'il faudrait améliorer**, et les leçons tirées à la fin d'une étape. Pas l'historique jour
par jour (ça, c'est le journal du labo) : le bilan.
*Exemples :* « la recherche est lente, à mettre dans un worker », « phase 4 finie : ce qui a bien
marché, ce qui a coincé, ce que je change pour la phase 5 ».
*Question à se poser :* « est-ce une leçon ou une amélioration pour la suite ? » → Iteration Logs.

## Et le reste ?

| Ce que tu cherches | Où c'est |
|---|---|
| Ce que tu as fait séance par séance, tes erreurs | le **journal du labo** : `07 Sandbox/NN nom/JOURNAL NN nom/` |
| Les tâches à cocher | le labo : `(C) TACHES NN nom.md` |
| Le code en cours, les essais | le labo |
| Le code qui marche | ce projet (dossier de code, après promotion) |

Le lien vers le labo est dans la section `## Sandbox` du `CLAUDE.md`.
