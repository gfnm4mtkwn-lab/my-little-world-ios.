# 🌍 My Little World

Un petit jeu de vie en format **portrait**, inspiré des Mii de la Wii : crée autant de personnages que tu veux, donne à chacun un métier et une vie, puis regarde ton village vivre !

## 🎮 Jouer

Ouvre simplement le fichier **`index.html`** dans le navigateur de ton iPhone (ou active GitHub Pages sur ce dépôt : *Settings → Pages → Branch: main*). Aucune installation : ta partie est sauvegardée automatiquement sur ton appareil. La vue 3D utilise Three.js chargé depuis un CDN (connexion requise pour la 3D ; sans connexion, le jeu bascule en vue 2D).

## ✨ Fonctionnalités

- **Créateur de personnage style Mii** : prénom, âge, couleur de peau, 6 coiffures, couleur des cheveux, yeux, bouche, tenue, accessoires (lunettes, casquette, chapeau…), personnalité — ou bouton 🎲 au hasard.
- **Personnages illimités** : crée-en autant que tu veux, ils vivent tous dans le village.
- **16 métiers** : médecin, policier, astronaute, détective, boulanger… chacun avec son salaire, son lieu de travail, de l'expérience et des niveaux (le salaire augmente !).
- **Une vraie vie pour chacun** : bonheur, énergie, satiété, argent, amitiés, humeur, activités selon l'heure (travail, repas, dodo…).
- **Interface façon Chaîne Mii (Wii)** : place au sol damier beige/blanc vue en plongée comme sur la console, barre du bas simplifiée à deux boutons (Créer et Rassembler en ligne), éditeur par catégories avec aperçu qui tourne en 3D.
- **Personnages en 3D animée et détaillés** : proportions réalistes, sourcils, nez, iris colorés, mèches de cheveux, vêtements avec col/boutons/ceinture, chaussures à lacets. Ils marchent avec ombres et reflets, discutent en bulles, et tu peux faire glisser la place pour tourner la caméra.
- **Profondeur façon Wii** : les Mii se baladent librement sur le damier, petits au fond et grands devant, avec ombres douces ; la caméra tourne autour de la place.
- **Simulation** : bouton ▶ Vivre pour laisser le temps passer, ou 🌅 Jour suivant (salaires versés, événements surprises).
- **Actions** : travailler, manger, dormir, jouer, discuter, faire du sport, changer de métier.
- **Vraie vue 3D** : caméra orbitale au doigt (glisser pour tourner/incliner, pincer pour zoomer), personnages et ville en 3D avec ombres portées, sélection d'un habitant au toucher.
- **Musique de fond douce façon Wii** : boucle originale générée en direct (boîte à musique, nappes, basse), bouton 🎵 pour l'activer/couper, petits sons d'interface.
- **Journal du village** : tout ce qui arrive à tes habitants, jour après jour.

## 📁 Fichiers

- `index.html` — le jeu complet (HTML/CSS/JS, un seul fichier).
- `ContentView.swift` — la première version du jeu en SwiftUI, conservée ici.

## Crédits et licences

- Personnages 3D, coiffures et animations : **Quaternius** (« Universal Base Characters » et « Universal Animation Library »), licence **CC0 1.0** (domaine public) — https://quaternius.com
- Moteur 3D : Three.js (licence MIT).
- Musique de fond : composition originale générée par le jeu, aucun morceau Nintendo.
