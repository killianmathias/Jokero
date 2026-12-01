# 🃏 Jokero

**[Jokero](https://jokero.killianmathias.fr)** is a roguelike card game inspired by [Balatro](https://www.playbalatro.com/), built with **Flutter** (Dart). The player builds poker hands, leverages **Jokers** with unique effects, and upgrades hand types with **Planet cards** to reach ever-higher scores and clear 8 successive antes.

<p align="center">
  <img src="assets/icon/app_icon.png" width="120" alt="Jokero Icon" />
</p>

---

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Installation & Running](#-installation--running)
- [Project Architecture](#-project-architecture)
- [Gameplay Overview](#-gameplay-overview)
- [Poker Hands](#-poker-hands)
- [Jokers](#-jokers)
- [Planet Cards](#-planet-cards)
- [Blinds & Boss Blinds](#-blinds--boss-blinds)
- [The Shop](#-the-shop)
- [Statistics](#-statistics)
- [Sound Effects](#-sound-effects)
- [Tests](#-tests)

---

## 🛠 Prerequisites

| Tool        | Minimum Version |
| ----------- | --------------- |
| Flutter SDK | `^3.13.3`       |
| Dart SDK    | `^3.13.3`       |

Verify your installation:

```bash
flutter doctor
```

---

## 🚀 Installation & Running

```bash
# 1. Clone the repository
git clone <repo-url>
cd jokero

# 2. Install dependencies
flutter pub get

# 3. Run on an emulator or connected device
flutter run
```

> **Note:** The game is designed for **landscape** orientation. It is locked automatically at startup.

To **build** the app:

```bash
# Android
flutter build apk

# iOS
flutter build ios
```

---

## 🏗 Project Architecture

The project follows an **MVVM** (Model-View-ViewModel) architecture:

```
lib/
├── main.dart                        # Entry point, screen routing
├── constants/
│   └── jokero_constants.dart        # Global constants, joker/planet/boss blind lists, colors
├── models/
│   ├── jokero_card.dart             # Card model (Rank, Suit)
│   ├── jokero_deck.dart             # Deck model (52 cards, draw, shuffle)
│   ├── jokero_hand.dart             # Player hand, card selection, JokeroPokerHand enum
│   ├── jokero_hand_evaluator.dart   # Poker hand evaluation
│   ├── jokero_score.dart            # Score (Chips × Mult)
│   ├── jokero_score_calculator.dart # Total score calculation pipeline
│   ├── jokero_joker.dart            # Base JokeroJoker class + 50 subclasses
│   ├── jokero_planet.dart           # Planet model (hand upgrades)
│   ├── jokero_blind.dart            # Normal blinds + 16 Boss Blinds
│   ├── jokero_ante.dart             # Ante (3 blinds per ante)
│   ├── jokero_shop.dart             # Shop (jokers + planets)
│   ├── jokero_game_state.dart       # Game state enum
│   └── jokero_stats_manager.dart    # Statistics management (SharedPreferences)
├── viewmodels/
│   └── game_view_model.dart         # Main ViewModel (ChangeNotifier)
├── views/
│   ├── home_view.dart               # Home screen (Play / Stats)
│   ├── blind_selection_view.dart    # Blind selection screen
│   ├── round_view.dart              # Game screen (hand, cards, buttons)
│   ├── shop_view.dart               # Shop (jokers + planets + slider)
│   ├── defeat_view.dart             # Game Over / Victory screen
│   ├── joker_list_view.dart         # Owned jokers bar (reorderable)
│   ├── jokero_card_widget.dart      # Playing card widget
│   ├── game_information_menu_view.dart # Side information panel
│   ├── stats_view.dart              # Statistics display
│   └── custom_text.dart             # Custom text widget (m6x11 font)
└── services/
    └── sound_service.dart           # Sound effects service
```

---

## 🎮 Gameplay Overview

The game consists of **8 antes**, each comprising **3 blinds** to beat:

```
Ante 1 ──► Ante 2 ──► ... ──► Ante 8 ──► VICTORY!
 │
 ├── Small Blind   (base score × 1.0, reward $3)
 ├── Big Blind     (base score × 1.5, reward $4)
 └── Boss Blind    (base score × 2.0, reward $5, special effect!)
```

### Game Flow

```mermaid
flowchart LR
    A["Main Menu"] --> B["Blind Selection"]
    B --> C["Play Phase"]
    C --> D{Score reached?}
    D -- Yes --> E["Shop"]
    D -- "No, out of hands" --> F["Game Over"]
    E --> B
    F --> A
```

### Play Phase

The player has:

- **4 hands** to play
- **3 discards** available
- **7 cards** in hand (drawn from a 52-card deck)
- Up to **5 cards** selectable per action

The score is calculated as:

$$\text{Score} = \text{Chips} \times \text{Mult}$$

Base **Chips** come from the poker hand played + the value of scoring cards. **Mult** is modified by owned Jokers.

---

## 🂡 Poker Hands

Each poker hand has base **Chips** and **Mult** values. These can be upgraded with Planet cards.

| Hand            | Chips | Mult | Associated Planet |
| --------------- | ----- | ---- | ----------------- |
| High Card       | 5     | 1    | Pluto             |
| Pair            | 10    | 2    | Mercury           |
| Two Pair        | 20    | 2    | Uranus            |
| Three of a Kind | 30    | 3    | Venus             |
| Straight        | 30    | 4    | Saturn            |
| Flush           | 35    | 4    | Jupiter           |
| Full House      | 40    | 4    | Earth             |
| Four of a Kind  | 60    | 7    | Mars              |
| Straight Flush  | 100   | 8    | Neptune           |
| Royal Flush     | 100   | 10   | The Sun           |

---

## 🃏 Jokers

Jokers are the core of your strategy. You can hold up to **5 Jokers** at once. Their **order matters**: some copy the effect of the Joker to their right or the leftmost one.

### Rarities

| Rarity       | Weight (spawn probability) |
| ------------ | -------------------------- |
| 🔵 Common    | 50                         |
| 🟢 Uncommon  | 25                         |
| 🔴 Rare      | 15                         |
| 🟣 Legendary | 10                         |

### Full Catalogue

<details>
<summary><strong>🔵 Common Jokers (28)</strong></summary>

| Joker                | Effect                                                  |
| -------------------- | ------------------------------------------------------- |
| **Joker**            | +4 Mult                                                 |
| **Greedy Joker**     | Diamond cards: +3 Mult                                  |
| **Lusty Joker**      | Heart cards: +3 Mult                                    |
| **Wrathful Joker**   | Spade cards: +3 Mult                                    |
| **Gluttonous Joker** | Club cards: +3 Mult                                     |
| **Abstract Joker**   | +3 Mult per Joker owned                                 |
| **Banner**           | +30 Chips per discard remaining                         |
| **Jolly Joker**      | +8 Mult if hand contains a Pair (or better)             |
| **Funny Joker**      | +12 Mult if hand contains Three of a Kind (or better)   |
| **Zany Joker**       | +10 Mult if hand contains Two Pair                      |
| **Mad Joker**        | +12 Mult if hand contains a Straight                    |
| **Crazy Joker**      | +10 Mult if hand contains a Flush                       |
| **Clever Joker**     | +50 Chips if hand contains a Pair (or better)           |
| **Devious Joker**    | +100 Chips if hand contains Three of a Kind (or better) |
| **Crafty Joker**     | +80 Chips if hand contains Two Pair                     |
| **Sly Joker**        | +100 Chips if hand contains a Straight                  |
| **Wily Joker**       | +80 Chips if hand contains a Flush                      |
| **Even Steven**      | Even cards (2,4,6,8,10): +4 Mult                        |
| **Odd Todd**         | Odd cards (A,3,5,7,9): +31 Chips                        |
| **Scholar**          | Aces played: +20 Chips, +4 Mult                         |
| **Scary Face**       | Face cards: +30 Chips                                   |
| **Smiley Face**      | Face cards: +5 Mult                                     |
| **Walkie Talkie**    | 10s or 4s played: +10 Chips, +4 Mult                    |
| **Photograph**       | First face card played: ×2 Mult                         |
| **Mystic Summit**    | +15 Mult when 0 discards remain                         |
| **Misprint**         | +0 to +23 Mult (random)                                 |
| **Half Joker**       | +20 Mult if ≤ 3 cards played                            |
| **Swashbuckler**     | Adds sell value of all other owned Jokers to Mult       |

</details>

<details>
<summary><strong>🟢 Uncommon Jokers (11)</strong></summary>

| Joker             | Effect                                                   |
| ----------------- | -------------------------------------------------------- |
| **Arrowhead**     | Spade cards: +50 Chips                                   |
| **Acrobat**       | ×3 Mult on the last hand                                 |
| **Onyx Agate**    | Club cards: +7 Mult                                      |
| **Bloodstone**    | 1 in 2 chance, Heart cards: ×1.5 Mult                    |
| **Rough Gem**     | Diamond cards: +25 Chips                                 |
| **Fibonacci**     | A, 2, 3, 5, 8: +8 Mult                                   |
| **Stencil Joker** | ×1 Mult per empty Joker slot                             |
| **Blackboard**    | ×3 Mult if all played cards are Spade/Club               |
| **Seeing Double** | ×2 Mult if a Club + another suit both score              |
| **Flower Pot**    | ×3 Mult if all 4 suits score                             |
| **Card Sharp**    | ×3 Mult if same poker hand was already played this round |

</details>

<details>
<summary><strong>🔴 Rare Jokers (8)</strong></summary>

| Joker             | Effect                                      |
| ----------------- | ------------------------------------------- |
| **Ancient Joker** | Random suit: ×1.5 Mult (changes each round) |
| **The Duo**       | ×2 Mult if Pair                             |
| **The Trio**      | ×3 Mult if Three of a Kind                  |
| **The Family**    | ×4 Mult if Four of a Kind                   |
| **The Order**     | ×3 Mult if Straight                         |
| **The Tribe**     | ×2 Mult if Flush                            |
| **Blueprint**     | Copies the Joker to its right               |
| **Brainstorm**    | Copies the leftmost Joker                   |

</details>

<details>
<summary><strong>🟣 Legendary Jokers (3)</strong></summary>

| Joker          | Effect                                   |
| -------------- | ---------------------------------------- |
| **Wee Joker**  | Gains +8 Chips per 2 played (cumulative) |
| **Triboulet**  | Kings and Queens: ×2 Mult each           |
| **The Monkey** | Mult grows with each blind defeated      |

</details>

---

## 🪐 Planet Cards

Planet cards **permanently upgrade** the base values (Chips and Mult) of a poker hand type. Each purchase increases the hand's **level**.

<p align="center">
  <img src="assets/planets/mercure.png" width="50" alt="Mercury" />
  <img src="assets/planets/venus.png" width="50" alt="Venus" />
  <img src="assets/planets/terre.png" width="50" alt="Earth" />
  <img src="assets/planets/mars.png" width="50" alt="Mars" />
  <img src="assets/planets/jupiter.png" width="50" alt="Jupiter" />
  <img src="assets/planets/saturne.png" width="50" alt="Saturn" />
  <img src="assets/planets/uranus.png" width="50" alt="Uranus" />
  <img src="assets/planets/neptune.png" width="50" alt="Neptune" />
  <img src="assets/planets/pluton.png" width="50" alt="Pluto" />
  <img src="assets/planets/sun.png" width="50" alt="The Sun" />
</p>

| Planet  | Upgraded Hand   | Chips/level | Mult/level | Cost |
| ------- | --------------- | :---------: | :--------: | :--: |
| Pluto   | High Card       |     +10     |     +1     |  $3  |
| Mercury | Pair            |     +15     |     +1     |  $3  |
| Uranus  | Two Pair        |     +20     |     +1     |  $3  |
| Venus   | Three of a Kind |     +20     |     +2     |  $3  |
| Saturn  | Straight        |     +25     |     +2     |  $3  |
| Jupiter | Flush           |     +15     |     +2     |  $3  |
| Earth   | Full House      |     +25     |     +2     |  $3  |
| Mars    | Four of a Kind  |     +30     |     +3     |  $3  |
| Neptune | Straight Flush  |     +40     |     +3     |  $3  |
| The Sun | Royal Flush     |     +50     |     +4     |  $3  |

> **Example:** Buying 2 Mercury cards upgrades your Pair hand from Lvl.1 (10 Chips, ×2 Mult) to Lvl.3 (40 Chips, ×4 Mult).

---

## 👁 Blinds & Boss Blinds

Each ante has 3 blinds. The first two are standard; the third is a random **Boss Blind** with a special effect:

| Boss Blind      |                                                            | Effect                                                    |
| --------------- | :--------------------------------------------------------: | --------------------------------------------------------- |
| **The Hook**    |  <img src="assets/blinds/boss/the_hook.png" width="30"/>   | Discards 2 random cards from your hand each time you play |
| **The Ox**      |   <img src="assets/blinds/boss/the_ox.png" width="30"/>    | Playing your most-played hand sets money to $0            |
| **The Wall**    |  <img src="assets/blinds/boss/the_wall.png" width="30"/>   | Score to reach × 4 (instead of × 2)                       |
| **The Club**    |  <img src="assets/blinds/boss/the_club.png" width="30"/>   | Club cards no longer score                                |
| **The Goad**    |  <img src="assets/blinds/boss/the_goad.png" width="30"/>   | Spade cards no longer score                               |
| **The Window**  | <img src="assets/blinds/boss/the_window.png" width="30"/>  | Diamond cards no longer score                             |
| **The Head**    |  <img src="assets/blinds/boss/the_head.png" width="30"/>   | Heart cards no longer score                               |
| **The Plant**   |  <img src="assets/blinds/boss/the_plant.png" width="30"/>  | Face cards (J, Q, K) no longer score                      |
| **The Psychic** | <img src="assets/blinds/boss/the_psychic.png" width="30"/> | Must play exactly 5 cards                                 |
| **The Water**   |  <img src="assets/blinds/boss/the_water.png" width="30"/>  | Start the round with 0 discards                           |
| **The Manacle** | <img src="assets/blinds/boss/the_manacle.png" width="30"/> | Hand size -1                                              |
| **The Eye**     |   <img src="assets/blinds/boss/the_eye.png" width="30"/>   | Cannot play the same hand type twice this round           |
| **The Mouth**   |  <img src="assets/blinds/boss/the_mouth.png" width="30"/>  | Only one hand type can be played the entire round         |
| **The Snake**   |  <img src="assets/blinds/boss/the_snake.png" width="30"/>  | 3 extra cards are drawn (and lost) after each hand        |
| **The Needle**  | <img src="assets/blinds/boss/the_needle.png" width="30"/>  | Only 1 hand can be played this round                      |
| **The Tooth**   |  <img src="assets/blinds/boss/the_tooth.png" width="30"/>  | Lose $1 per card played                                   |

---

## 🛒 The Shop

After beating each blind, the player enters the shop:

- **3 random Jokers** to buy (weighted by rarity)
- **3 random Planet cards** to buy
- **Reroll** button to refresh the selection (cost: $5)
- **Next Round** button to proceed to the next blind

A **slider** in the top-right of the purchase area lets you switch between the **Jokers** view and the **Planets** view:

- 🃏 Joker icon → Jokers for sale
- 🪐 Planet icon → Planet cards for sale

Purchased Jokers can be **sold** later for half their purchase price (rounded up). **Joker order** can be rearranged via drag & drop.

---

## 📊 Statistics

The game records **persistent statistics** (via `SharedPreferences`) viewable from the main menu:

- 🏆 **Best hand** — highest score achieved in a single hand
- 🎯 **Favourite hand** — most-played poker hand type
- 🃏 **Cards played** — total number of cards played
- 🗑️ **Cards discarded** — total number of cards discarded
- 💰 **Money earned** — total cumulative earnings
- 🔄 **Rerolls** — total number of shop rerolls
- 🤡 **Jokers purchased** — total number of jokers bought

Current game statistics are displayed on the **Game Over** or **Victory** screen.

---

## 🔊 Sound Effects

The game features sound effects for enhanced immersion:

| Action             | Sound                  |
| ------------------ | ---------------------- |
| Play a hand / Buy  | `button.wav`           |
| Discard            | `cancel.wav`           |
| Earn money         | `coin1-7.wav` (random) |
| Card played        | `card1-3.wav`          |
| Multiplier applied | `multhit1-2.wav`       |
| Victory            | `win.wav`              |

---

## 🧪 Tests

The project includes unit tests for core models:

```bash
flutter test
```

| Test File                              | Coverage                     |
| -------------------------------------- | ---------------------------- |
| `test/models/card_test.dart`           | Card image path verification |
| `test/models/Deck_test.dart`           | Deck card count verification |
| `test/models/hand_evaluator_test.dart` | All poker hand evaluations   |

Tested hands: High Card, Pair, Two Pair, Three of a Kind, Straight, Low Straight (A-5), Flush, Full House, Four of a Kind, Straight Flush, Royal Flush.

---

## 📄 License

University project — M1 S7 Mobile.
