# Dauphine VS Etudiants

Jeu de tower defense en C développé dans le cadre d'un projet de licence, utilisant SDL2 pour le rendu graphique.

Le joueur défend des couloirs face à des vagues d'étudiants en plaçant des tourelles aux emplacements stratégiques. Le jeu propose 5 niveaux de difficulté croissante, dont un mode infini, avec système de sauvegarde de partie et classement des meilleurs scores par niveau.

## Fonctionnalités

- 6 types de tourelles aux coûts et effets différents
- Génération de vagues d'ennemis par niveau, avec un mode infini à génération aléatoire
- Sauvegarde / reprise de partie en cours
- Classement des 10 meilleurs scores par niveau
- Animations (sprites), effets visuels (explosions, feu), interface de menu et de pause

## Prérequis

Le jeu nécessite SDL2 et SDL2_ttf.

**Ubuntu / Debian :**
```
sudo apt install libsdl2-2.0-0 libsdl2-ttf-2.0-0 libsdl2-dev libsdl2-ttf-dev
```

**macOS (Homebrew) :**
```
brew install sdl2 sdl2_ttf pkg-config
```

## Compilation et lancement

```
make
```

Cela compile le projet puis lance `./main.exe`. Pour recompiler sans lancer le jeu :

```
make main.exe
```

Pour nettoyer le binaire compilé :

```
make clean
```

La compilation s'appuie sur `pkg-config` pour localiser SDL2/SDL2_ttf, ce qui la rend portable entre Linux et macOS sans chemin d'inclusion codé en dur.

## Structure du projet

```
main.c            point d'entrée, boucle de jeu principale
scr/              implémentation (étudiants, tourelles, projectiles, graphismes, sauvegarde)
headers/          déclarations correspondantes
assets/           sprites et images (BMP)
fonts/            polices utilisées pour l'interface
niveaux/          configuration de chaque niveau et fichiers de meilleurs scores
```

## Notes techniques

Les assets sont au format BMP non compressé plutôt que PNG : ce choix a été fait après des difficultés rencontrées avec SDL2_image sur l'environnement de développement d'origine, `SDL_LoadBMP` étant disponible nativement dans SDL2 sans dépendance supplémentaire.
