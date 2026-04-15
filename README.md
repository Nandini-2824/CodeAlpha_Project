# CodeAlpha_Project
This is a project includes the internship task that I had made for my internship at CodeAlpha in python programming. In this project I created a simple text-based Hangman game where the player guesses a word one letter at a time.

# 🎮 Hangman Game (Console Version)

A simple **text-based Hangman game** built using Python.
The player attempts to guess a randomly selected word, one letter at a time, with a limited number of incorrect guesses.

---

## 🎯 Project Goal

Create a basic Hangman game that runs in the **console**, focusing on core programming concepts like loops, conditionals, and data structures.

---

## ⚙️ Features

* 🔤 Random word selection from a predefined list of 5 words
* ⌨️ Letter-by-letter user input via console
* ❌ Maximum of 6 incorrect guesses allowed
* 📊 Displays progress after each guess
* 🏁 Win/Lose condition handling
* 🔁 Continuous gameplay using loops

---

## 🧠 Key Concepts Used

* `random` module (for word selection)
* `while` loop (game loop control)
* `if-else` statements (decision making)
* Strings (word handling)
* Lists (storing words and guesses)

---

## ▶️ How to Run

1. Make sure Python is installed on your system
2. Clone this repository:

   ```
   git clone https://github.com/your-username/hangman-game.git
   ```
3. Navigate to the project folder:

   ```
   cd hangman-game
   ```
4. Run the game:

   ```
   python hangman.py
   ```

---

## 🎮 How to Play

* The program selects a random word from a list
* You guess one letter at a time
* Correct guesses reveal letters in the word
* Incorrect guesses reduce your remaining attempts
* You lose after **6 wrong guesses**
* You win if you guess the word before running out of attempts

---

## 📌 Example Gameplay

```
Word: _ _ _ _ _
Guess a letter: a
Correct!

Word: _ a _ _ _
Guess a letter: z
Wrong! Attempts left: 5
```

---

## 🔮 Future Improvements

* Add difficulty levels (easy/medium/hard)
* Expand the word list
* Add hints for words
* Convert to GUI or web-based version

---

## 🙌 Learning Outcome

This project helps strengthen understanding of:

* Control flow (loops & conditions)
* User input handling
* Basic game logic implementation

---

## 📄 License

This project is open-source and free to use for learning purposes.

