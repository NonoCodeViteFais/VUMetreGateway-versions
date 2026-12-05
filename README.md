# VUMètre Système — installateurs

VU-mètres des 16 entrées d'une gateway Adamson, avec l'entrée physique choisie par la priorité d'entrée, et
niveaux des enceintes amplifiées (entrée, canaux d'amplification, limiteurs), rangées par groupe.
Application pour Windows 10 et 11 (64 bits), qui fonctionne à côté d'ArrayIntelligence 1.4. Anciennement
VUMetreGateway : le nom des fichiers d'installation ne change pas.

## Télécharger

### [⬇ VUMètre Système 0.5.0 — installateur Windows](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.0/VUMetreGateway-0.5.0-installation.exe)

`VUMetreGateway-0.5.0-installation.exe` — 36,5 Mo — publiée le 05/12/2026

SHA-256 : `c6fcb2eca1ef7926f6b058ff00386fbb48c7473a5ff4ec518985a8bdb57c3743`

### [⬇ Guide complet d'utilisation (PDF)](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.0/Guide_VUMetreGateway.pdf)

`Guide_VUMetreGateway.pdf` — 3,2 Mo — installation, utilisation, réglages, journaux, mises à jour, dépannage. Il est aussi installé avec l'application (menu Démarrer, dossier VUMètre Système).

Notes et versions précédentes : [Releases](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases).

## Nouveautés de la version 0.5.0

Nouveautés de la version 0.5.0 : invisible pour AI, enceintes en bandes

- VUMètre Système n'apparaît plus dans la liste des appareils d'AI. Il était vu comme une gateway nommée
  « VUMetreGateway-<nom du PC> » : il ne s'annonce plus du tout sur le réseau. La lecture des gateways et des
  enceintes ne change pas.
- Enceintes affichées en bandes, une par groupe, comme la bande du bas de la page Meter d'AI :
  - numéro de la boîte dans sa ligne (« #n »), lu dans l'enceinte ;
  - inspecteur toujours affiché : zone, numéro et VU-mètres de l'enceinte choisie ;
  - bandes de taille M ou G.
- Groupe plus large que le panneau, au choix :
  - Défiler : une seule ligne, et une flèche au bord signale les enceintes cachées (rouge si l'une limite) ;
  - Lignes : les enceintes passent à la ligne.
- Groupe affiché choisi dans une liste déroulante, en rouge quand une enceinte d'un groupe non affiché limite.
- Ordre des groupes au choix : glisser le bandeau d'un groupe, ou clic droit → Monter, Descendre, En premier,
  En dernier, Ranger par nom.
- Le repère « LIM n » indique le nom du groupe qui limite quand on ne le voit pas (« LIM 2 · Retours »).
- Barre au-dessus des VU-mètres de la gateway plus compacte : menu des vues, orientation à côté.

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
