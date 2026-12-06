# VUMètre Système — installateurs

VU-mètres des 16 entrées d'une gateway Adamson, avec l'entrée physique choisie par la priorité d'entrée, et
niveaux des enceintes amplifiées (entrée, canaux d'amplification, limiteurs), rangées par groupe.
Application pour Windows 10 et 11 (64 bits), qui fonctionne à côté d'ArrayIntelligence 1.4. Anciennement
VUMetreGateway : le nom des fichiers d'installation ne change pas.

## Télécharger

### [⬇ VUMètre Système 0.5.2 — installateur Windows](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.2/VUMetreGateway-0.5.2-installation.exe)

`VUMetreGateway-0.5.2-installation.exe` — 36,6 Mo — publiée le 06/12/2026

SHA-256 : `557235dd609666c2a7769e13f0192872328b25cc310cbcdf03e6129b1d7ef0c8`

### [⬇ Guide complet d'utilisation (PDF)](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.5.2/Guide_VUMetreGateway.pdf)

`Guide_VUMetreGateway.pdf` — 3,5 Mo — installation, utilisation, réglages, journaux, mises à jour, dépannage. Il est aussi installé avec l'application (menu Démarrer, dossier VUMètre Système).

Notes et versions précédentes : [Releases](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases).

## Nouveautés de la version 0.5.2

Nouveautés de la version 0.5.2 : DSP des bridges

- Les DSP des bridges placés dans une zone d'AI s'affichent dans le groupe de cette zone, après les enceintes, comme
  dans la page Meter d'AI : case Type « Bridge », case ID « DSP n ».
- Deux barres par DSP : I (entrée du DSP) et O (sortie), de −60 à +24 dB, sans limiteur.
- Les DSP qui ne sont dans aucune zone ne sont pas affichés. La zone de chaque DSP est lue dans le bridge, en lecture
  seule, et relue régulièrement comme celle des enceintes.
- Comme une enceinte, un DSP peut être placé dans un autre groupe ou renommé (clic droit), et ouvert dans
  l'inspecteur ou le détail.
- Le titre du panneau compte les DSP à part (« 20 en ligne sur 20 + 3 DSP »).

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
