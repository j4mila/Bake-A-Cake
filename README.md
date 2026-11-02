# Bake-A-Cake

An interactive cake-building memory game written in Python with the **Turtle** graphics library.

You're shown a picture of a randomly generated cake. Memorize it, then rebuild it layer by layer (batter, frosting and topping) before the timer runs out. Get every layer right and you win; miss one and you'll have to try again.

> Built in November 2024 in Chicago, Illinois.

---

## Features

- **Three difficulty modes** with taller cakes and longer timers as you go up
- **Randomized cake goals.** Every round generates a new combination of batter, frosting and topping.
- **Custom hand-made graphics** for every screen, button, ingredient and cake layer
- **Click-based gameplay.** Pick ingredients by clicking on their boxes.
- **Win and fail screens** that tell you how you did

## Game Modes

| Mode   | Batter Tiers | Frosting | Topping | Timer |
|--------|:------------:|:--------:|:-------:|:-----:|
| Easy   | 1            | ✅       | ✅      | 45s   |
| Medium | 2            | ✅       | ✅      | 60s   |
| Hard   | 3            | ✅       | ✅      | 90s   |

On Medium and Hard, you build the cake from the bottom tier up.

## Ingredients

| Batter      | Frosting   | Topping           |
|-------------|------------|-------------------|
| Vanilla     | Vanilla    | Rainbow Sprinkles |
| Strawberry  | Strawberry | Chocolate Chips   |
| Chocolate   | Chocolate  | Strawberries      |
| Red Velvet  | Pistachio  | Blueberries       |
| Carrot      |            |                   |

That gives 80 possible cakes on Easy, 400 on Medium and 2,000 on Hard.

## How to Play

1. Click **Start** on the welcome screen.
2. Choose a difficulty: **Easy**, **Medium** or **Hard**.
3. Read the instructions and press **Start** to see your goal cake.
4. Study the cake, then press **Ready** when you've memorized it.
5. Rebuild the cake by clicking the correct option at each step:
   - **Batter** (one pick per tier, bottom to top)
   - **Frosting**
   - **Topping**
6. Match every layer to win!

Click **End** at any time on the mode-select screen to return to the welcome screen.

## Getting Started

### Requirements

- Python 3.x
- `turtle` and `tkinter` (both included with standard Python installs)

> **Linux users:** if you get a `tkinter` import error, install it with `sudo apt install python3-tk`.

### Installation

```bash
git clone https://github.com/jsaunz/Bake-A-Cake.git
cd Bake-A-Cake
```

### Run the Game

```bash
python main.py
```

*(Replace `main.py` with the name of the game file if it differs.)*

> All `.gif` assets must be in the **same folder** as the Python file. Turtle loads shapes by relative path, so run the game from inside the project directory.

## Project Structure

```
Bake-A-Cake/
├── main.py                     # Game logic
│
├── # Screens & backgrounds
├── welcomescreen.gif
├── cakebg.gif
├── instructionsbg.gif
├── forestbg.gif
├── gamestart.gif
├── successscreen.gif
├── cyanwhite.gif
├── chalkboard.gif
├── baker.gif
├── cakegoal.gif
│
├── # Buttons
├── startbutton.gif   endbutton.gif   in_startbutton.gif   readybutton.gif
├── easybutton.gif    mediumbutton.gif   hardbutton.gif
│
├── # Selection boxes & directions
├── b_vanillabox.gif  b_strbrrybox.gif  b_chocobox.gif  b_redvelbox.gif  b_carrotbox.gif
├── f_pistachbox.gif  t_rainbowbox.gif  t_blubrrybox.gif
├── b_directions.gif  f_directions.gif  t_directions.gif
│
├── # Cake layers
├── vanillabatter.gif  strwbrrybatter.gif  chocobatter.gif  redbatter.gif  carrotbatter.gif
├── *_tier2.gif  *_tier3.gif                 # Batter layers for Medium/Hard
├── vanilla_frosting.gif  strbrry_frosting.gif  choco_frosting.gif  pistach_frosting.gif
└── rainbowspr_topping.gif  chocochips_topping.gif  strbrry_topping.gif  blubrry_topping.gif
```

## Built With

- **Python 3**
- **Turtle Graphics** for rendering, sprites and click handling
- **`random`** for generating cake goals
- **`time`** for the countdown timer

### Concepts Used

- **Functions** that organize each screen, mode and ingredient selection
- **Conditionals** that check each player choice against the goal cake
- **Loops** that drive the countdown timer
- **Event handling** through Turtle's `onclick()` for interactive buttons
- **Global state** that tracks goals, progress and game result across screens

## Known Issues & Future Improvements

- The countdown uses a `while` loop with `time.sleep()`, which blocks Turtle's event loop. Switching to `screen.ontimer()` would let the timer and clicks run at the same time and enable a real time-out loss.
- Retry and Next Level buttons are drafted but not yet wired up.
- The three modes share a lot of near-identical code. Refactoring with dictionaries and parameterized functions (e.g., `select_batter(mode, tier, flavor)`) would cut the file size significantly.
- Add a score or streak counter across rounds.

## Author

**jsaunz** · [GitHub](https://github.com/jsaunz)
