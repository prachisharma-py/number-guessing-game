# 🎯 Number Guessing Game – Python Project

## 📌 Project Description

This **Number Guessing Game** is a terminal-based Python application where the player tries to guess a randomly chosen number between 1 and 100. The game features two difficulty levels—**easy** and **hard**—which determine how many guesses the player gets.

The game gives feedback on each guess, indicating whether it's too high or too low, and ends when the correct number is guessed or the player runs out of attempts.

It’s a great beginner-level project for learning about:

- Control flow with conditionals and loops  
- Functions and return values  
- User input handling  
- Random number generation  

---

## 💡 Features

- 🎮 **Interactive Gameplay**: The player attempts to guess a randomly selected number.
- 🎚️ **Difficulty Levels**:
  - Easy Mode: 10 guesses  
  - Hard Mode: 5 guesses  
- 🔁 **Feedback Loop**: Tells the player if the guess is too high or too low.
- ✅ **Win Condition**: Player wins by guessing the correct number within the allowed attempts.
- ❌ **Lose Condition**: Game ends with a loss if all attempts are used up.
- 🎨 **ASCII Art Logo**: Enhances game aesthetics via a custom logo (from `number_guessing_art.py`).

---

## 🛠️ Technologies Used

- **Language**: Python 3

- **Modules**:
  - `random` – for generating the secret number

- **Files**:
  - `number_guessing.py`: Contains all game logic
  - `number_guessing_art.py`: Holds the ASCII logo for display

---

## 🚀 How the Game Works

1. A random number between 1 and 100 is selected.
2. The player chooses a difficulty level (`easy` or `hard`).
3. The player makes guesses while the game provides feedback:
   - If the guess is too high → **"Too high."**
   - If too low → **"Too low."**
   - If correct → **"You got it!"**
4. The game continues until the player guesses correctly or runs out of turns.

---

