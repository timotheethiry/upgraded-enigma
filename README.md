# Angular MVP – Jeu en ligne collaboratif

## Description

Cette version est un **prototype 100 % front-end** développé avec Angular.  
Le but est de tester les premières mécaniques du jeu et de vérifier le modèle de domaine en pratique.

## Documentation

Toutes les informations conceptuelles, ADR, et modèle DDD sont centralisées dans le dossier `docs/` parent (en local dans cette version) :

- [README global](../docs/README.md)
- [ADR](../docs/adr/0001-initial-approach.md)
- [Modèle de domaine](../docs/domain-model.md)

## Objectifs du MVP

- Gestion des sessions et des participants.
- Mise en place d’un tour avec carte situationnelle fictive.
- Attribution des valeurs (cartes chiffres) aux participants.
- Collecte des réponses et classement par le groupe.
- Persistance locale via `localStorage`.
- Architecture Angular claire avec services, composants et modèles.

## État

- Prototype fonctionnel côté front.
- Mécaniques de jeu encore en cours de conception.
- Version initiale destinée aux tests internes, non publique.

## Instructions

1. Installer les dépendances :

```bash
npm install
```

## ADR 0001 - Approche initiale (copie)

### Contexte

Le projet démarre comme une expérimentation autour d’un jeu collaboratif et créatif.  
L’objectif est de travailler sur la conception et le développement progressif d’une application de jeu en ligne.

### Décision

- Commencer par une application 100 % front-end avec Angular avec un gameplay sur un seul écran partagé.
- Gérer l’état du jeu en mémoire côté client (avec persistance dans le `localStorage` pour le MVP).
- Documenter le modèle de domaine et les règles au fur et à mesure.
- Prévoir une évolution ultérieure vers un back-end NestJS pour un gameplay realtime multi-device.

### Conséquences

- Le MVP pourra être mis en ligne rapidement pour tester les premières mécaniques.
- Le projet reste ouvert à des évolutions de conception sans contrainte forte à ce stade.
- Les règles et le vocabulaire utilisés seront originaux et définis par l’équipe projet.

## Modèle de domaine (en cours de conception)

### Contexte Modèle

Le jeu repose sur des tours successifs où les participants interagissent à partir de situations ou de consignes.  
Le modèle de domaine vise à formaliser les éléments stables du jeu sans reprendre les mécaniques d’autres éditeurs.

### Concepts actuels (phase exploratoire)

- **Session** : une partie en cours, incluant l’ensemble des joueurs et des tours.
- **Participant** : une personne prenant part à une session.
- **Tour** : unité de jeu pendant laquelle une situation est proposée et les participants interagissent.
- **Carte situationnelle** : élément déclencheur du tour, définissant une consigne ou un thème original (consignes et thèmes encore à définir).
- **Réponse** : contribution d’un participant (texte, mime, autre forme d’expression).
- **Classement/Organisation** : manière dont les réponses sont disposées, validées ou jugées par le groupe (modalités encore à définir).
- **Score** : mécanisme de suivi de la progression collective ou individuelle (modalités encore à définir).

### Remarques

- Les termes et concepts sont volontairement génériques pour garder une liberté créative.
- Le vocabulaire et les mécaniques finales seront précisés après plusieurs itérations de conception.
- Ce modèle ne doit pas être considéré comme figé.

### État Modèle

En cours de conception.
