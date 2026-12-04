# VUMetreGateway — installateurs

VU-mètres des 16 entrées d'une gateway Adamson, avec l'entrée physique choisie par la priorité d'entrée.
Application pour Windows 10 et 11 (64 bits), qui fonctionne à côté d'ArrayIntelligence 1.4.

## Télécharger

### [⬇ VUMetreGateway 0.3.0 — installateur Windows](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.3.0/VUMetreGateway-0.3.0-installation.exe)

`VUMetreGateway-0.3.0-installation.exe` — 35,6 Mo — publiée le 04/12/2026

SHA-256 : `8d31005647a377d9420ff7b08209f5402cee3242fd034ef38f7a3ab6e4a82921`

### [⬇ Guide complet d'utilisation (PDF)](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases/download/v0.3.0/Guide_VUMetreGateway.pdf)

`Guide_VUMetreGateway.pdf` — 2,1 Mo — installation, utilisation, réglages, journaux, mises à jour, dépannage. Il est aussi installé avec l'application (menu Démarrer, dossier VUMetreGateway).

Notes et versions précédentes : [Releases](https://github.com/NonoCodeViteFais/VUMetreGateway-versions/releases).

## Nouveautés de la version 0.3.0

Nouveautés de la version 0.3.0 : nouvel affichage

- Plus d'onglets : la trame brute s'ouvre dans une fenêtre Diagnostic séparée (menu ☰ → Diagnostic, ou Ctrl+D).
- Choix de la gateway dans le bandeau, en puces ou en liste déroulante au choix. Il est masqué quand une seule
  gateway est détectée. Les gateways peuvent être renommées (clic droit) : « Façade », « Délais »…
- Barre d'affichage :
  - choisir les entrées affichées (puces 1 à 16, retenues pour chaque gateway) ;
  - vues enregistrées (« Batterie », « Plateau »…) rappelées d'un clic ;
  - masquer les entrées sans source ;
  - VU-mètres verticaux ou horizontaux.
- Clic droit sur un VU-mètre : le masquer, le renommer, effacer sa crête.
- Crêtes : un clic sur le voyant ou le chiffre efface la crête de ce VU-mètre, un double-clic toutes les crêtes ;
  Échap reste disponible. Le bouton « Effacer les crêtes » disparaît.
- Fenêtre étroite : rien ne disparaît. Les groupes passent à la ligne et les noms des entrées s'écrivent à la
  verticale.
- Nouvelle fenêtre Réglages (menu ☰ ou Ctrl+,) : carte réseau, affichage, mises à jour.
- Guide complet mis à jour (26 pages).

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
