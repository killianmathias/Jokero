# 🃏 Jokero

**Jokero** est un jeu de cartes roguelike inspiré de [Balatro](https://www.playbalatro.com/), développé en **Flutter** (Dart). Le joueur compose des mains de poker, exploite des **Jokers** aux effets uniques et améliore ses mains grâce aux **cartes Planètes** pour atteindre des scores toujours plus élevés et franchir 8 mises (antes) successives.

<p align="center">
  <img src="assets/icon/app_icon.png" width="120" alt="Icône Jokero" />
</p>

---

## 📋 Table des matières

- [Prérequis](#-prérequis)
- [Installation et lancement](#-installation-et-lancement)
- [Architecture du projet](#-architecture-du-projet)
- [Déroulement d'une partie](#-déroulement-dune-partie)
- [Les mains de poker](#-les-mains-de-poker)
- [Les Jokers](#-les-jokers)
- [Les cartes Planètes](#-les-cartes-planètes)
- [Les Blindes et Boss Blindes](#-les-blindes-et-boss-blindes)
- [La Boutique (Shop)](#-la-boutique-shop)
- [Statistiques](#-statistiques)
- [Effets sonores](#-effets-sonores)
- [Tests](#-tests)

---

## 🛠 Prérequis

| Outil       | Version minimale |
| ----------- | ---------------- |
| Flutter SDK | `^3.13.3`        |
| Dart SDK    | `^3.13.3`        |

Vérifiez votre installation :

```bash
flutter doctor
```

---

## 🚀 Installation et lancement

```bash
# 1. Cloner le dépôt
git clone <url-du-repo>
cd jokero

# 2. Installer les dépendances
flutter pub get

# 3. Lancer sur un émulateur ou appareil connecté
flutter run
```

> **Note :** Le jeu est conçu pour une orientation **paysage** (landscape). L'orientation est verrouillée automatiquement au démarrage.

Pour **builder** l'application :

```bash
# Android
flutter build apk

# iOS
flutter build ios
```

---

## 🏗 Architecture du projet

Le projet suit une architecture **MVVM** (Model-View-ViewModel) :

```
lib/
├── main.dart                        # Point d'entrée, routing entre les écrans
├── constants/
│   └── jokero_constants.dart        # Constantes globales, listes de jokers/planètes/boss blindes, couleurs
├── models/
│   ├── jokero_card.dart             # Modèle Carte (Rank, Suit)
│   ├── jokero_deck.dart             # Modèle Deck (52 cartes, pioche, mélange)
│   ├── jokero_hand.dart             # Main du joueur, sélection de cartes, enum JokeroPokerHand
│   ├── jokero_hand_evaluator.dart   # Évaluation des combinaisons de poker
│   ├── jokero_score.dart            # Score (Jetons × Multi)
│   ├── jokero_score_calculator.dart # Pipeline de calcul du score total
│   ├── jokero_joker.dart            # Classe de base JokeroJoker + 50 sous-classes
│   ├── jokero_planet.dart           # Modèle Planète (amélioration des mains)
│   ├── jokero_blind.dart            # Blindes normales + 16 Boss Blindes
│   ├── jokero_ante.dart             # Ante (3 blindes par mise)
│   ├── jokero_shop.dart             # Boutique (jokers + planètes)
│   ├── jokero_game_state.dart       # Enum des états du jeu
│   └── jokero_stats_manager.dart    # Gestion des statistiques (SharedPreferences)
├── viewmodels/
│   └── game_view_model.dart         # ViewModel principal (ChangeNotifier)
├── views/
│   ├── home_view.dart               # Écran d'accueil (Jouer / Stats)
│   ├── blind_selection_view.dart    # Sélection de la blinde
│   ├── round_view.dart              # Écran de jeu (main, cartes, boutons)
│   ├── shop_view.dart               # Boutique (jokers + planètes + slider)
│   ├── defeat_view.dart             # Écran de défaite / victoire
│   ├── joker_list_view.dart         # Barre de jokers possédés (réordonnables)
│   ├── jokero_card_widget.dart      # Widget carte à jouer
│   ├── game_information_menu_view.dart # Panneau latéral d'informations
│   ├── stats_view.dart              # Affichage des statistiques
│   └── custom_text.dart             # Widget texte personnalisé (police m6x11)
└── services/
    └── sound_service.dart           # Service d'effets sonores
```

---

## 🎮 Déroulement d'une partie

Le jeu se déroule en **8 mises** (antes), chacune composée de **3 blindes** à franchir :

```
Mise 1 ──► Mise 2 ──► ... ──► Mise 8 ──► VICTOIRE !
 │
 ├── Petite Blinde   (score de base × 1.0, récompense 3$)
 ├── Grosse Blinde   (score de base × 1.5, récompense 4$)
 └── Boss Blinde     (score de base × 2.0, récompense 5$, effet spécial !)
```

### Flux de jeu

```mermaid
flowchart LR
    A["Menu Principal"] --> B["Sélection de Blinde"]
    B --> C["Phase de Jeu"]
    C --> D{Score atteint ?}
    D -- Oui --> E["Boutique"]
    D -- Non, plus de mains --> F["Game Over"]
    E --> B
    F --> A
```

### Phase de jeu

Le joueur dispose de :

- **4 mains** à jouer
- **3 défausses** disponibles
- **7 cartes** en main (piochées depuis un deck de 52 cartes)
- Jusqu'à **5 cartes** sélectionnables par action

Le score est calculé comme suit :

$$\text{Score} = \text{Jetons} \times \text{Multi}$$

Les **Jetons** de base viennent de la main de poker jouée + la valeur des cartes marquantes. Le **Multi** est modifié par les Jokers possédés.

---

## 🂡 Les mains de poker

Chaque main de poker a des valeurs de base en **Jetons** et **Multi**. Ces valeurs peuvent être améliorées grâce aux cartes Planètes.

| Main                | Jetons | Multi | Planète associée |
| ------------------- | ------ | ----- | ---------------- |
| Carte Haute         | 5      | 1     | Pluton           |
| Paire               | 10     | 2     | Mercure          |
| Double Paire        | 20     | 2     | Uranus           |
| Brelan              | 30     | 3     | Vénus            |
| Suite               | 30     | 4     | Saturne          |
| Couleur             | 35     | 4     | Jupiter          |
| Main Pleine         | 40     | 4     | Terre            |
| Carré               | 60     | 7     | Mars             |
| Quinte Flush        | 100    | 8     | Neptune          |
| Quinte Flush Royale | 100    | 10    | The Sun          |

---

## 🃏 Les Jokers

Les Jokers sont le cœur de la stratégie. Vous pouvez posséder jusqu'à **5 Jokers** simultanément. Leur **ordre compte** : certains copient l'effet du Joker à leur droite ou tout à gauche.

### Raretés

| Rareté        | Poids (probabilité d'apparition) |
| ------------- | -------------------------------- |
| 🔵 Commun     | 50                               |
| 🟢 Peu commun | 25                               |
| 🔴 Rare       | 15                               |
| 🟣 Légendaire | 10                               |

### Catalogue complet

<details>
<summary><strong>🔵 Jokers Communs (28)</strong></summary>

| Joker                   | Effet                                                |
| ----------------------- | ---------------------------------------------------- |
| **Joker**               | +4 Multi                                             |
| **Joker Avide**         | Cartes Carreau : +3 Multi                            |
| **Joker Lubrique**      | Cartes Cœur : +3 Multi                               |
| **Joker Furieux**       | Cartes Pique : +3 Multi                              |
| **Joker Glouton**       | Cartes Trèfle : +3 Multi                             |
| **Joker Abstrait**      | +3 Multi par Joker possédé                           |
| **Bannière**            | +30 Jetons par défausse restante                     |
| **Joker Jovial**        | +8 Multi si Paire (ou mieux)                         |
| **Joker Drôle**         | +12 Multi si Brelan (ou mieux)                       |
| **Joker Loufoque**      | +10 Multi si Double Paire                            |
| **Joker Cinglé**        | +12 Multi si Suite                                   |
| **Joker Maboul**        | +10 Multi si Couleur                                 |
| **Joker Futé**          | +50 Jetons si Paire (ou mieux)                       |
| **Joker Rusé**          | +100 Jetons si Brelan (ou mieux)                     |
| **Joker Astucieux**     | +80 Jetons si Double Paire                           |
| **Joker Sournois**      | +100 Jetons si Suite                                 |
| **Joker Habile**        | +80 Jetons si Couleur                                |
| **Pair-fect**           | Cartes paires (2,4,6,8,10) : +4 Multi                |
| **Impair-méable**       | Cartes impaires (As,3,5,7,9) : +31 Jetons            |
| **Érudit**              | As joués : +20 Jetons, +4 Multi                      |
| **Visage effrayant**    | Figures : +30 Jetons                                 |
| **Visage souriant**     | Figures : +5 Multi                                   |
| **Talkie-walkie**       | 10 ou 4 joués : +10 Jetons, +4 Multi                 |
| **Photographie**        | 1ère Figure jouée : X2 Multi                         |
| **Sommet mystique**     | +15 Multi à 0 défausse restante                      |
| **Erreur d'impression** | +0 à +23 Multi (aléatoire)                           |
| **Demi-Joker**          | +20 Multi si ≤ 3 cartes jouées                       |
| **Bretteur**            | Ajoute la valeur de vente des autres Jokers au Multi |

</details>

<details>
<summary><strong>🟢 Jokers Peu Communs (11)</strong></summary>

| Joker                | Effet                                               |
| -------------------- | --------------------------------------------------- |
| **Pointe de flèche** | Pique : +50 Jetons                                  |
| **Acrobate**         | X3 Multi sur la dernière main                       |
| **Agate Onyx**       | Trèfle : +7 Multi                                   |
| **Pierre de sang**   | 1/2 chance, Cœur : X1.5 Multi                       |
| **Gemme brute**      | Carreau : +25 Jetons                                |
| **Fibonacci**        | As, 2, 3, 5, 8 : +8 Multi                           |
| **Pochoir de Joker** | X1 Multi par emplacement vide                       |
| **Tableau noir**     | X3 Multi si tout Pique/Trèfle                       |
| **Vision double**    | X2 Multi si Trèfle + autre couleur marquent         |
| **Pot de fleurs**    | X3 Multi si les 4 couleurs marquent                 |
| **Tricheur**         | X3 Multi si même type de main rejoué dans la manche |

</details>

<details>
<summary><strong>🔴 Jokers Rares (8)</strong></summary>

| Joker              | Effet                                                 |
| ------------------ | ----------------------------------------------------- |
| **Joker Ancien**   | Couleur aléatoire : X1.5 Multi (change chaque manche) |
| **Le Duo**         | X2 Multi si Paire                                     |
| **Le Trio**        | X3 Multi si Brelan                                    |
| **La Famille**     | X4 Multi si Carré                                     |
| **L'Ordre**        | X3 Multi si Suite                                     |
| **La Tribu**       | X2 Multi si Couleur                                   |
| **Plan**           | Copie le Joker à sa droite                            |
| **Remue-méninges** | Copie le Joker tout à gauche                          |

</details>

<details>
<summary><strong>🟣 Jokers Légendaires (3)</strong></summary>

| Joker           | Effet                                   |
| --------------- | --------------------------------------- |
| **P'tit Joker** | Gagne +8 Jetons par 2 joué (cumulatif)  |
| **Triboulet**   | Rois et Reines : X2 Multi chacun        |
| **Le Singe**    | Multi croissant à chaque blinde vaincue |

</details>

---

## 🪐 Les cartes Planètes

Les cartes Planètes permettent d'**améliorer de manière permanente** les valeurs de base (Jetons et Multi) d'un type de main de poker. Chaque achat augmente le **niveau** de la main associée.

<p align="center">
  <img src="assets/planets/mercure.png" width="50" alt="Mercure" />
  <img src="assets/planets/venus.png" width="50" alt="Vénus" />
  <img src="assets/planets/terre.png" width="50" alt="Terre" />
  <img src="assets/planets/mars.png" width="50" alt="Mars" />
  <img src="assets/planets/jupiter.png" width="50" alt="Jupiter" />
  <img src="assets/planets/saturne.png" width="50" alt="Saturne" />
  <img src="assets/planets/uranus.png" width="50" alt="Uranus" />
  <img src="assets/planets/neptune.png" width="50" alt="Neptune" />
  <img src="assets/planets/pluton.png" width="50" alt="Pluton" />
  <img src="assets/planets/sun.png" width="50" alt="The Sun" />
</p>

| Planète | Main améliorée      | Jetons/niveau | Multi/niveau | Coût |
| ------- | ------------------- | :-----------: | :----------: | :--: |
| Pluton  | Carte Haute         |      +10      |      +1      |  3$  |
| Mercure | Paire               |      +15      |      +1      |  3$  |
| Uranus  | Double Paire        |      +20      |      +1      |  3$  |
| Vénus   | Brelan              |      +20      |      +2      |  3$  |
| Saturne | Suite               |      +25      |      +2      |  3$  |
| Jupiter | Couleur             |      +15      |      +2      |  3$  |
| Terre   | Main Pleine         |      +25      |      +2      |  3$  |
| Mars    | Carré               |      +30      |      +3      |  3$  |
| Neptune | Quinte Flush        |      +40      |      +3      |  3$  |
| The Sun | Quinte Flush Royale |      +50      |      +4      |  3$  |

> **Exemple :** Si vous achetez 2 cartes Mercure, votre main Paire passe de Niv.1 (10 Jetons, ×2 Multi) à Niv.3 (40 Jetons, ×4 Multi).

---

## 👁 Les Blindes et Boss Blindes

Chaque mise comporte 3 blindes. Les deux premières sont classiques, la troisième est un **Boss Blinde** aléatoire avec un effet spécial :

| Boss Blinde     |                                                            | Effet                                                                 |
| --------------- | :--------------------------------------------------------: | --------------------------------------------------------------------- |
| **L'Hameçon**   |  <img src="assets/blinds/boss/the_hook.png" width="30"/>   | Défausse 2 cartes aléatoires de la main à chaque main jouée           |
| **Le Boeuf**    |   <img src="assets/blinds/boss/the_ox.png" width="30"/>    | Jouer la main la plus jouée fixe l'argent à 0$                        |
| **Le Mur**      |  <img src="assets/blinds/boss/the_wall.png" width="30"/>   | Score à atteindre × 4 (au lieu de × 2)                                |
| **Le Club**     |  <img src="assets/blinds/boss/the_club.png" width="30"/>   | Les cartes Trèfle ne marquent plus de points                          |
| **L'Aiguillon** |  <img src="assets/blinds/boss/the_goad.png" width="30"/>   | Les cartes Pique ne marquent plus de points                           |
| **La Fenêtre**  | <img src="assets/blinds/boss/the_window.png" width="30"/>  | Les cartes Carreau ne marquent plus de points                         |
| **La Tête**     |  <img src="assets/blinds/boss/the_head.png" width="30"/>   | Les cartes Cœur ne marquent plus de points                            |
| **La Plante**   |  <img src="assets/blinds/boss/the_plant.png" width="30"/>  | Les Figures (Valet, Dame, Roi) ne marquent plus de points             |
| **Le Médium**   | <img src="assets/blinds/boss/the_psychic.png" width="30"/> | Oblige à jouer exactement 5 cartes                                    |
| **L'Eau**       |  <img src="assets/blinds/boss/the_water.png" width="30"/>  | Commence le round avec 0 défausse                                     |
| **Le Carcan**   | <img src="assets/blinds/boss/the_manacle.png" width="30"/> | Taille de la main -1                                                  |
| **L'Œil**       |   <img src="assets/blinds/boss/the_eye.png" width="30"/>   | Impossible de jouer un type de main déjà joué ce round                |
| **La Bouche**   |  <img src="assets/blinds/boss/the_mouth.png" width="30"/>  | Un seul type de main peut être joué pendant tout le round             |
| **Le Serpent**  |  <img src="assets/blinds/boss/the_snake.png" width="30"/>  | 3 cartes supplémentaires sont piochées (et perdues) après chaque main |
| **L'Aiguille**  | <img src="assets/blinds/boss/the_needle.png" width="30"/>  | Seulement 1 main jouable ce round                                     |
| **La Dent**     |  <img src="assets/blinds/boss/the_tooth.png" width="30"/>  | Perd 1$ par carte jouée                                               |

---

## 🛒 La Boutique (Shop)

Après chaque blinde vaincue, le joueur accède à la boutique :

- **3 Jokers** aléatoires à acheter (pondérés par rareté)
- **3 cartes Planètes** aléatoires à acheter
- Bouton **Relancer** pour rafraîchir l'offre (coût : 5$)
- Bouton **Manche suivante** pour passer à la blinde suivante

Un **slider** en haut à droite de la zone d'achat permet de basculer entre la vue **Jokers** et la vue **Planètes** :

- 🃏 Icône Joker → liste des Jokers en vente
- 🪐 Icône Planète → liste des cartes Planètes en vente

Les Jokers achetés peuvent être **vendus** ultérieurement à la moitié de leur prix d'achat (arrondi au supérieur). L'**ordre des Jokers** peut être modifié par drag & drop.

---

## 📊 Statistiques

Le jeu enregistre des **statistiques persistantes** (via `SharedPreferences`) consultables depuis le menu principal :

- 🏆 **Meilleure main** — score le plus élevé obtenu en une seule main
- 🎯 **Main favorite** — le type de main le plus joué
- 🃏 **Cartes jouées** — nombre total de cartes jouées
- 🗑️ **Cartes défaussées** — nombre total de cartes défaussées
- 💰 **Argent gagné** — total cumulé de gains
- 🔄 **Nombre de relances** — nombre total de rerolls effectués
- 🤡 **Jokers acquis** — nombre total de jokers achetés

Les statistiques de la partie en cours sont affichées sur l'écran de **Game Over** ou de **Victoire**.

---

## 🔊 Effets sonores

Le jeu intègre des effets sonores pour améliorer l'immersion :

| Action                   | Son                       |
| ------------------------ | ------------------------- |
| Jouer une main / Acheter | `button.wav`              |
| Défausser                | `cancel.wav`              |
| Gagner de l'argent       | `coin1-7.wav` (aléatoire) |
| Carte jouée              | `card1-3.wav`             |
| Multiplicateur appliqué  | `multhit1-2.wav`          |
| Victoire                 | `win.wav`                 |

---

## 🧪 Tests

Le projet inclut des tests unitaires pour les modèles principaux :

```bash
flutter test
```

| Fichier de test                        | Couverture                                     |
| -------------------------------------- | ---------------------------------------------- |
| `test/models/card_test.dart`           | Vérification des chemins d'images des cartes   |
| `test/models/Deck_test.dart`           | Vérification du nombre de cartes dans le deck  |
| `test/models/hand_evaluator_test.dart` | Évaluation de toutes les combinaisons de poker |

Les mains testées : Carte Haute, Paire, Double Paire, Brelan, Suite, Suite basse (As-5), Couleur, Main Pleine, Carré, Quinte Flush, Quinte Flush Royale.

---

## 📄 Licence

Projet universitaire — M1 S7 Mobile.
