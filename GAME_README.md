# מפעל הבובות - The Doll Factory Horror Game

A complete Hebrew RTL horror escape room game built in pure HTML/CSS/JavaScript. No dependencies required!

## File Location
`/sessions/stoic-nifty-turing/mnt/outputs/doll_factory_horror.html`

## Game Overview

You are **טיילרג'וש (TylerJosh)**, a detective who enters the abandoned Doll Factory to investigate the mysterious disappearance of Dr. Frankendoll. But once you enter, the door locks behind you. The only way out is through three levels of puzzles and combat against creepy dolls.

## Key Features

### 1. Randomized Door Codes
- Each game generates a new random 4-digit door code
- Code digits are revealed by solving riddles correctly
- Player must collect all 4 digits to open the exit door

### 2. Large Riddle Pool (12+ per level, 4 randomly selected each game)

**Level 1 - World Countries:** 12 riddles about geography
- Example: "לאיזו מדינה שייך מגדל אייפל?" (Which country owns the Eiffel Tower?)

**Level 2 - Harry Potter Books 1-3:** 12 riddles about the Harry Potter series
- Example: "מי כתב את היומן שגיני מצאה?" (Who wrote the diary Ginny found?)

**Level 3 - Contemporary Music:** 12 riddles about Twenty One Pilots and similar bands
- Example: "מאיזו עיר מגיעים Twenty One Pilots?" (Which city are Twenty One Pilots from?)

### 3. Scalable Enemy Combat System

**Level 1 Combat:** 3 weak dolls
- HP: 15 each
- Damage: 4-8 per attack

**Level 2 Combat:** 4 stronger dolls
- HP: 30 each
- Damage: 10-16 per attack

**Boss Fight:** Dr. Frankendoll
- HP: 180
- Damage: 15-28 per attack

### 4. Interactive Room System

Three explorable rooms with clickable zones:

**Room 1 - Factory Production Hall:**
- Cupboard (old shelves)
- Testing Table (with microscope)
- Bulletin Board (with creepy notes)
- Factory Machine (conveyor belt)

**Room 2 - Assembly Workshop:**
- Assembly Workstation
- Chemical Cabinet
- Operating Table
- Computer Terminal

**Room 3 - Dr. Frankendoll's Office:**
- Portrait (of the mad scientist)
- Bookshelf (with potion bottles)
- Writing Desk (with journal)
- Crystal Ball (mystical corner)

### 5. SVG Room Backgrounds
- Embedded as base64 data URLs for each room
- Atmospheric horror aesthetics with dark colors and lighting effects
- 4 clickable zones per room positioned over the artwork

### 6. Action-Based Combat Mechanics

**Player Actions:**
- **Click dolls** to attack (10-15 damage)
- **Press SPACE** to dodge (60% success rate)
- **Press H** to heal (15-25 HP, 3 uses per level)

**Enemy Actions:**
- Dolls attack every 2.5-4 seconds randomly
- Real-time combat loop with damage calculations
- Combat ends when all enemies are defeated

### 7. Story & Atmosphere

**Typewriter Intro Effect:**
- Story text appears character-by-character as the game loads
- Sets the horror mood with narrative about the Doll Factory

**Creepy Audio Cues (console logs):**
- Random spooky quotes appear during gameplay
- Mix of Hebrew and English: "I... love... you...", "אל תברח... אין לאן..."

**Visual Effects:**
- Scanlines overlay for retro horror feel
- Red text flicker animations
- Vignette darkening on edges
- Pulsing glow effects on buttons

### 8. Full Game Flow

1. **Intro Screen** - Typewriter story with play button
2. **Room 1** - Explore and solve 4 riddles to collect door code digits
3. **Combat 1** - Defeat 3 weak dolls (elevator scene)
4. **Room 2** - Repeat riddle solving in new environment
5. **Combat 2** - Defeat 4 stronger dolls
6. **Room 3** - Final riddles before boss
7. **Boss Fight** - Defeat Dr. Frankendoll (180 HP)
8. **Victory Screen** - Escaped the Doll Factory!

## Styling Details

- **Font:** Creepster (titles) + Rubik (body text)
- **Color Scheme:** Dark reds, blacks, and golden accents
- **Animations:** Flicker, pulse, float, bob, spin effects
- **RTL Support:** Full Hebrew right-to-left text direction
- **Vignette Effect:** Dark edges for atmosphere

## Game Mechanics

### Riddle System
- 4 riddles shown per room
- Each correct answer = 1 door code digit
- Wrong answer = -10 HP
- All 4 must be solved before door button appears

### Health System
- Starting HP: 100
- Heal uses: 3 per level
- Game Over if HP reaches 0

### Victory Conditions
- Defeat all enemies in each level
- Collect all 4 door code digits per room
- Correctly enter the randomly generated code
- Survive the boss fight

## Technical Features

- **Single HTML File:** Complete game in one file (~1075 lines)
- **No External Dependencies:** Uses only Google Fonts CDN
- **Inline CSS:** All styling in `<style>` tag
- **Pure JavaScript:** Game logic in `<script>` tag
- **Responsive Design:** Adapts to different screen sizes
- **Keyboard Support:** SPACE for dodge, H for heal
- **Mouse Support:** Click to attack, click floor to move

## How to Play

1. Open the HTML file in any modern web browser
2. Read the intro story (typewriter effect)
3. Click "להיכנס למפעל" (Enter the Factory)
4. Click zones to answer riddles
5. Collect 4 door code digits
6. Type the code to advance
7. Defeat dolls in combat using click-to-attack mechanics
8. Use SPACE to dodge and H to heal
9. Repeat for 3 levels
10. Defeat the boss to win!

## Browser Compatibility

- Chrome/Chromium
- Firefox
- Safari
- Edge
- Any modern browser supporting HTML5 Canvas, CSS Grid, and ES6

---

Enjoy the horror! 🎭💀
