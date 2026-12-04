# VUMetreGateway — installateurs

VU-mètres des 16 entrées d'une gateway Adamson, avec l'entrée physique choisie par la priorité d'entrée.
Application pour Windows 10 et 11 (64 bits), qui fonctionne à côté d'ArrayIntelligence 1.4.

## Télécharger

### [⬇ VUMetreGateway 0.2.0 — installateur Windows](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.2.0/VUMetreGateway-0.2.0-installation.exe)

`VUMetreGateway-0.2.0-installation.exe` — 34.1 Mo — publiée le 04/12/2026

SHA-256 : `780ce5d66910e1e773ade46111a67199838e06d30e8b563ad77773a56cd508d5`

Notes et versions précédentes : [Releases](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases).

## Nouveautés de la version 0.2.0

Nouveautés de la version 0.2.0

- Sous chaque VU-mètre, l'entrée physique qui alimente l'entrée de la gateway, choisie par la priorité d'entrée réglée
  dans AI : ANALOG n (vert), AES n (bleu), AVB (violet), NONE (gris). La pastille suit les bascules de priorité.
- Les VU-mètres sont ceux des 16 entrées de la gateway après la priorité d'entrée (constaté sur le matériel).
- Recherche automatique des mises à jour au lancement (menu ☰ → Rechercher les mises à jour…). Sans Internet,
  rien ne s'affiche.
- Procédure d'essai : questions 2.5 et 2.6 (sources des entrées et bascule de priorité).

Les réglages (VUMetreGateway.json) et les journaux sont conservés.

## Installation

1. Lancer l'installateur sur le PC d'exploitation (droits d'administrateur). Il est autonome : runtime Visual C++,
   service Bonjour s'il manque, règle du pare-feu, procédure d'essai (PDF) dans le menu Démarrer.
2. L'installateur n'est pas signé : si Windows SmartScreen l'arrête, cliquer sur *Informations complémentaires*
   puis *Exécuter quand même*.
3. Ensuite, VUMetreGateway cherche lui-même les nouvelles versions ici à chaque lancement (menu ☰ →
   *Rechercher les mises à jour…*) et propose de les installer.

Ce dépôt ne contient que les installateurs publiés ; il est mis à jour à chaque nouvelle version.
