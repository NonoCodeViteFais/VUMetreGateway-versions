# VUMètre Système — installateurs

VU-mètres des 16 entrées d'une gateway Adamson, avec l'entrée physique choisie par la priorité d'entrée, et
niveaux des enceintes amplifiées (entrée, canaux d'amplification, limiteurs), rangées par groupe.
Application pour Windows 10 et 11 (64 bits), qui fonctionne à côté d'ArrayIntelligence 1.4. Anciennement
VUMetreGateway : le nom des fichiers d'installation ne change pas.

## Télécharger

### [⬇ VUMètre Système 0.5.1 — installateur Windows](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.1/VUMetreGateway-0.5.1-installation.exe)

`VUMetreGateway-0.5.1-installation.exe` — 36,6 Mo — publiée le 06/12/2026

SHA-256 : `bafffbd71d5141b74cfce2ade694767ef2bbc8a6376b54bccabec71995abbabf`

### [⬇ Guide complet d'utilisation (PDF)](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.1/Guide_VUMetreGateway.pdf)

`Guide_VUMetreGateway.pdf` — 3,5 Mo — installation, utilisation, réglages, journaux, mises à jour, dépannage. Il est aussi installé avec l'application (menu Démarrer, dossier VUMètre Système).

Notes et versions précédentes : [Releases](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases).

## Nouveautés de la version 0.5.1

Nouveautés de la version 0.5.1 : canal cardioïde des VGt et VGx

- VGt et VGx : nouvelle barre C, le canal cardioïde, qu'AI reçoit mais n'affiche pas. Comme les autres canaux, elle
  montre le niveau de sortie et la réduction de gain du limiteur (voyant LIM compris).
- Inspecteur un peu plus large, pour que la barre C tienne sans serrer les autres.
- Dans un groupe, les enceintes suivent leur numéro de boîte (#1, #2…), même celles placées dans un groupe autre
  que leur zone.

Les réglages (VUMetreGateway.json) et les journaux sont conservés.

## Installation

1. Lancer l'installateur sur le PC d'exploitation (droits d'administrateur). Il est autonome : runtime Visual C++,
   service Bonjour s'il manque, règle du pare-feu, guide complet et procédure d'essai (PDF) dans le menu
   Démarrer.
2. L'installateur n'est pas signé : si Windows SmartScreen l'arrête, cliquer sur *Informations complémentaires*
   puis *Exécuter quand même*.
3. Ensuite, VUMetreGateway cherche lui-même les nouvelles versions ici à chaque lancement (menu ☰ →
   *Rechercher les mises à jour…*) et propose de les installer.

Ce dépôt ne contient que les installateurs publiés ; il est mis à jour à chaque nouvelle version.
