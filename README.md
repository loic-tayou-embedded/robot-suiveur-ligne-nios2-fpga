# Système embarqué de commande de robot suiveur de ligne (Nios II + FPGA DE0-Nano)

Projet réalisé en binôme en 5ᵉ année de cycle ingénieur (Polytech Paris-Saclay) :
conception d’un **système embarqué de suivi de ligne** basé sur une carte **DE0-Nano**
(Cyclone IV) et un processeur **Nios II**, pilotant un robot mobile équipé de 7 capteurs
infrarouges de sol et de deux moteurs à courant continu.

L’architecture combine :

- une partie **matérielle** (VHDL sur FPGA) : filtrage des capteurs, calcul de la position de
  la ligne, automates de suivi de ligne et de rotation, génération PWM moteurs ;
- une partie **logicielle** (C bare-metal sur Nios II) : supervision via des
  sorties PIO (`START_SL`, `START_ROT`, `DIR_ROT`) et lecture des signaux d’état
  (`FIN_SL`, `FIN_ROT`, `READY`, `START`).

---

## 🎯 Objectifs du projet

- Concevoir un **système de controle embarquée** permettant au robot de suivre une ligne noire dans un labyrinthe
  (ligne au sol) de manière autonome.
- Exploiter 7 **capteurs infrarouges** de sol (acquisition via un **ADC 12 bits** connecté en SPI à la DE0-Nano).
- Piloter les **moteurs** avec une **PWM** adaptée (fréquence et rapport cyclique calibrés expérimentalement).
- Gérer la **perte de ligne** par rotation sur place, jusqu’à retrouver la piste.
- Implémenter la **supervision du comportement** (enchaînement suivi ↔ rotation ↔ nouveau suivi)
  via un programme C sur Nios II.

---

## 🧱 Architecture globale

### Plateforme matérielle

- Carte **DE0-Nano** (FPGA Cyclone IV),
- Processeur softcore **Nios II**,
- ADC 12 bits relié en **SPI** pour l’acquisition des 7 capteurs IR de sol,
- PIO pour :
  - la commande des automates VHDL (sorties `START_SL`, `START_ROT`, `DIR_ROT`),
  - le retour d’état (`FIN_SL`, `FIN_ROT`, `READY`, `START`),
  - éventuels LEDs / boutons pour le debug.

### Chaîne de traitement des capteurs (VHDL)

- `capteurs_sol_seuil.vhd`  
  Filtrage / seuillage des valeurs analogiques converties par l’ADC (IR “ligne” vs “fond”) pour produire un vecteur de
  capteurs binaires (ligne vue / non vue).

- `position_ligne.vhd`  
  À partir des 7 capteurs binarisés, calcule une **position de ligne** `pos_ligne` (excentrée à gauche, à droite, centrée)
  utilisée par l’automate de suivi.

### Automates de commande (VHDL)

- `Automate_suiveur_de_ligne.vhd`  
  - Entrées : `pos_ligne`, signaux de start/stop, infos capteurs.  
  - Sorties : consignes de vitesse pour chaque moteur (via la PWM) pour maintenir le robot sur la ligne
    (correction de trajectoire en temps réel).

- `Automate_gestion_rotation.vhd`  
  - Entrées : `start_rot`, direction de rotation, info “ligne retrouvée”…  
  - Sorties : commandes moteurs adaptées à une **rotation sur place** (moteurs en sens opposés), plus un signal `FIN_ROT`
    indiquant la fin de la manœuvre (ligne retrouvée).

### Commande des moteurs

- `PWM_generation.vhd`  
  Génération des signaux **PWM** pour les deux moteurs :
  - fréquence calculée à partir de l’horloge (50 MHz → 16 kHz),
  - ratio ajusté en fonction des consignes (vitesse nominale, ralentissement, arrêt).

- `Mux.vhd`  
  Multiplexage des commandes issues des différents automates (suivi de ligne vs rotation) vers les blocs PWM.

- `pll_2freqs.vhd`  
  Génération d'une fréquence adaptée à l'acquisition des données capteurs.

### Intégration globale

- `TOP_LEVEL.vhd`  
  Intègre tous les blocs :
  - interface vers Nios II via PIO,
  - connexion capteurs IR ↔ ADC ↔ traitement VHDL,
  - génération des signaux moteurs,
  - câblage des signaux de commande `START_SL`, `START_ROT`, `DIR_ROT` et des signaux d’état `FIN_SL`, `FIN_ROT`, `READY`.

---

## 🧠 Supervision logicielle (C bare-metal sur Nios II)

Le programme C (bare-metal, sans HAL) se trouve dans `software/main.c`.
Les registres PIO sont accédés directement par des pointeurs mémoire-mappés :

- `pio_output` : bits de commande
  - bit 0 : `START_SL` (démarrage du suivi de ligne),
  - bit 1 : `START_ROT` (démarrage de la rotation),
  - bit 2 : `DIR_ROT` (sens de rotation).

- `pio_input` : bits de retour d’état
  - bit 0 : `FIN_SL`  (fin de suivi de ligne),
  - bit 1 : `READY`   (capteurs prêts / état cohérent),
  - bit 2 : `FIN_ROT` (fin de rotation),
  - bit 3 : `START`   (ordre de départ utilisateur).

### Logique de supervision

Pseudo-comportement du `main()` :

1. **Attente d’un START utilisateur** :  
   Tant que le bit `START` n’est pas à 1, le programme reste en attente.

2. **Phase de suivi de ligne** (tant que `FIN_SL` est à 0) :
   - s’assure que `START_ROT` est à 0,
   - attend que `READY` soit dans l’état attendu,
   - active `START_SL` pour lancer / relancer l’automate de suivi,
   - attend que `FIN_SL` passe à 1 (fin de suivi – fin de segment de ligne).

3. **Phase de rotation** (si `FIN_SL` est à 1) :
   - désactive `START_SL`,
   - fixe `DIR_ROT` (sens de rotation),
   - active `START_ROT` pour lancer l’automate de rotation,
   - attend que `FIN_ROT` passe à 1,
   - coupe `START_ROT`,
   - attend que `READY` soit à nouveau dans l’état attendu,
   - réactive `START_SL` pour repartir en suivi de ligne.

4. Retour à l’étape 2, ce qui donne un comportement du type :
   > suivi de ligne → fin de segment → rotation → nouveau suivi → …

La **supervision globale** (enchaînement suivi / rotation / nouveau suivi) est donc réalisée en **C**, tandis que le suivi fin de la ligne et la rotation proprement dite sont gérés par les automates VHDL.

---

## 🔬 Ce que j’ai réalisé (contribution personnelle)

- Mise en place de l’**interface Nios II ↔ FPGA** via PIO mémoire-mappés (bits `START_SL`, `START_ROT`, `DIR_ROT`,
  `FIN_SL`, `FIN_ROT`, `READY`, `START`).
- **Caractérisation des moteurs** du robot :
  - calcul de la fréquence PWM à partir de l’horloge de la carte,
  - mesures expérimentales des rapports cycliques de démarrage (hors sol / sur sol),
  - choix d’une vitesse minimale fiable pour un suivi stable.
- Conception en **VHDL** des blocs de traitement :
  - `position_ligne` (calcul de la position de la ligne),
  - `Automate_suiveur_de_ligne`,
  - `Automate_gestion_rotation`,
  - `PWM_generation`, `Mux`, intégration dans `TOP_LEVEL`.
- Développement du code **C bare-metal sur Nios II** pour :
  - superviser les automates matériels (logique `START`, `FIN_SL`, `FIN_ROT`, `READY`),
  - enchaîner automatiquement les phases suivi ↔ rotation ↔ nouveau suivi,
  - gérer l’interaction utilisateur via le signal `START`.

---

## 🛠 Outils & environnement

- **Intel Quartus Prime** pour la synthèse FPGA (DE0-Nano / Cyclone IV),
- **Platform Designer / Qsys** pour l’intégration Nios II + PIO,
- **ModelSim** pour la simulation VHDL,
- Environnement **Altera monitor program** pour la compilation et le chargement du programme C.

---

## 📂 Organisation du dépôt (suggestion)

```text
src/        # VHDL : capteurs_sol_seuil, position_ligne, Automate_suiveur_de_ligne,
            #        Automate_gestion_rotation, PWM_generation, Mux, pll_2freqs, TOP_LEVEL…
software/   # Code C bare-metal sur Nios II (main.c)
quartus/    # Projet Quartus / Qsys (système Nios II + PIO)
sim/        # Testbenches & scripts ModelSim (optionnel)
doc/        # Compte-rendu, schémas, notes de projet
