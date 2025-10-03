# The Mind en ligne

Projet universitaire - Système et Réseaux
--Licence 3 Informatique - Université de Bourgogne--
Année 2024-2025

## Description
Implémentation en réseau du jeu de société "The Mind" avec une architecture client-serveur en C. Le jeu permet à des joueurs humains et des bots de jouer ensemble en respectant la règle fondamentale : aucune communication directe entre joueurs.

## Technologies utilisées 
> Langage: C
> Protocole: TCP
> Threads: POSIX
> Bibliothèque: libharu (génération PDF pour statistiques)

## Architecture
> Architecture client-serveur
> Thread principal pour acceptation
> Un thread dédié par client
> Gestionnaire de jeu central
> Système de statistiques

## Structures du projet
TheMind/
      include/   #Fichiers d'en-tête(.h)
      src/       
        server/  #Code du serveur
        client/  #Code des clients
        common/  #Code partagé
      bin/       #Exécutables
      Makefile

## Compilation
```bash
make all
