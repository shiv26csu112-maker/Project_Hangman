# Project_Hangman
A console-based Hangman word guessing game developed using C programming
# Hangman: The Ultimate Word Guessing Challenge

## 1. Project Details

- **Project Title:** Hangman: The Ultimate Word Guessing Challenge
- **Game Chosen:** Hangman – Word Guessing Game
- **Subject:** FOCP-I (C Programming)
- **Team Name:** Code Breakers
- **Section:** C
- **Programming Language:** C

## 2. Team Members

| S.No. | Name | Roll Number | Contribution |
|---|---|---|---|
| 1 | Shiv Kumar | 26csu112 | Team Leader, coordination, code integration and documentation |
| 2 | Akshat Tyagi | 26csu122 | Word list, categories, hints and random word selection |
| 3 | Prayag Rao | 26csu118 | Input validation and difficulty-level logic |
| 4 | Jeet Yadav | 26csu132 | Hangman display, lives and score tracking |

## 3. Project Description

Hangman is a console-based word-guessing game developed using C programming. The program randomly selects one word from a predefined list of 10 words and displays it as underscores. The player guesses one letter at a time with the help of a category hint. A correct guess reveals the matching letter, while an incorrect guess reduces the six available lives. The player wins by revealing the complete word before all lives are used.

## 4. Features Implemented

- Main menu with Play Game, Instructions and Exit options.
- Random selection of one word from a predefined list of 10 words.
- Five types of category hints:
  - Animal
  - Fruit
  - Country
  - Sport
  - C Programming
- Hidden-word display using underscores.
- Correctly guessed letters are revealed.
- Input validation to accept alphabetic characters only.
- Repeated-letter detection.
- Six lives for guessing the word.
- Wrong-letter display.
- Hangman drawing for each incorrect guess.
- Win/loss result showing the secret word.

## 5. C Concepts Used

- **Arrays and Strings:** Store words, hints, hidden words and incorrect guesses.
- **Pointers:** Access word and hint strings.
- **User-defined Functions:** Divide the program into smaller functions.
- **Loops:** Repeat the menu and guessing process.
- **Conditional Statements:** Check correct and incorrect guesses.
- **Switch Statement:** Handle menu choices and Hangman drawings.
- **Random Number Generation:** Select a random word using `rand()` and `srand()`.
- **Character Handling:** Use `isalpha()` and `tolower()`.
- **Input/Output:** Use `printf()`, `scanf()` and `getchar()`.

## 6. Program Structure

| Function Name | Purpose |
|---|---|
| `main()` | Initialises random number generation and displays the menu. |
| `showMenu()` | Displays Play Game, Instructions and Exit options. |
| `showInstructions()` | Explains the game rules. |
| `clearLine()` | Clears remaining input characters. |
| `drawHangman()` | Displays the Hangman figure. |
| `revealLetter()` | Reveals matching letters in the secret word. |
| `playGame()` | Controls the complete gameplay. |

## 7. How to Compile and Run

Save the source code as `Mini_project.c`.

**Compile using GCC:**

```bash
gcc -Wall Mini_project.c -o hangman
```

**Run on Windows:**

```bash
hangman.exe
```

**Run on Linux/macOS:**

```bash
./hangman
```

## 8. Screenshots

The project includes screenshots showing:

1. Main Menu
2. Gameplay
3. Scoreboard / Result

## 9. Challenges Faced and Learning

The main challenges were managing character arrays and strings, revealing all matching letters, validating user input and keeping track of incorrect guesses and remaining lives.

This project helped us practise pointers, arrays, user-defined functions, loops, conditional statements, switch statements, random number generation and character-handling functions in C.

## 10. Repository Link

https://github.com/shiv26csu112-maker/Project_Hangman

## Conclusion

The Hangman project provides practical experience in C programming through an interactive word-guessing game. It improves our understanding of programming logic, arrays, strings, functions and random number generation.
