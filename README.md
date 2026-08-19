# Digital Cricket 🏏

A console-based cricket game developed in **Java** where the player
competes against the computer in a hand-cricket-style match.

The game uses random number generation for the computer's
batting/bowling choices and allows the player to make decisions through
console input.

## 🎮 Game Overview

Digital Cricket simulates a simple cricket match between the player and
the computer.

The game includes:

-   Player name input
-   Toss using Heads/Tails
-   Bat or Bowl decision after winning the toss
-   Computer randomly choosing whether to bat or bowl when it wins the
    toss
-   Batting and bowling using numbers from **1 to 6**
-   Automatic dismissal when the player's and computer's numbers match
-   Score calculation
-   Target-based second innings
-   Match result: Win, Loss, or Tie
-   Option to play multiple matches

## 📜 Rules

1.  The player enters a number between **1 and 6**.
2.  The computer randomly generates a number between **1 and 6**.
3.  If the two numbers match, the current batsman is **out**.
4.  If the numbers do not match, the batsman's selected number is added
    to the score.
5.  The team batting second continues until it is out or reaches/exceeds
    the required target.
6.  The player or computer with the higher score wins.
7.  If both scores are equal, the match is declared a tie.

## 🪙 Toss

At the beginning of every match, the player chooses:

``` text
H - Heads
T - Tails
```

The computer randomly generates Heads or Tails.

If the player's choice matches the computer's result, the player wins
the toss and can choose:

``` text
1. Bat
2. Bowl
```

If the computer wins the toss, it randomly decides whether to bat or
bowl.

## 🏏 Match Flow

``` text
Start
  │
  ▼
Enter Player Name
  │
  ▼
Toss
  │
  ├── Player Wins
  │      │
  │      └── Choose Bat / Bowl
  │
  └── Computer Wins
         │
         └── Computer Chooses Bat / Bowl
  │
  ▼
First Innings
  │
  ▼
Second Innings
  │
  ▼
Compare Scores
  │
  ├── Player Score > Computer Score
  │        └── Player Wins
  │
  ├── Player Score = Computer Score
  │        └── Match Tied
  │
  └── Player Score < Computer Score
           └── Computer Wins
  │
  ▼
Play Again?
  │
  ├── Yes → New Match
  └── No  → Exit
```

## 🛠️ Technologies Used

-   **Java**
-   Java Collections (`java.util`)
-   `Scanner` for console input
-   `Random` for computer decisions and number generation
-   Object-oriented programming concepts and modular methods
-   Console-based application development

## 📁 Project Structure

``` text
Digital Cricket/
│
└── DigitalCricket.java
```

## 🔧 Main Methods

### `toss()`

Handles the toss between the player and computer.

It generates the computer's toss result randomly and compares it with
the player's choice.

### `comp_batting1()`

Handles the computer's first-innings batting.

The computer generates a random batting number between 1 and 6 while the
player provides bowling numbers.

### `comp_batting2(int user_score)`

Handles the computer batting second.

The computer receives the player's score as the target and continues
batting until it is out or its score exceeds the player's score.

### `user_batting1(String user)`

Handles the player's first-innings batting.

The player enters numbers from 1 to 6 while the computer generates
random bowling numbers.

### `user_batting2(String user, int comp_score)`

Handles the player's second-innings batting.

The player's target is based on the computer's first-innings score.

### `main()`

Controls the overall game:

-   Displays the welcome message and rules
-   Accepts the player's name
-   Handles the toss
-   Determines batting/bowling order
-   Runs both innings
-   Compares final scores
-   Allows the player to start another match

## ▶️ How to Run

### Prerequisites

Install a Java Development Kit (JDK) that supports the
`Random.nextInt(origin, bound)` API used by the project.

Verify Java installation:

``` bash
java -version
javac -version
```

### Compile

Open a terminal in the directory containing `DigitalCricket.java` and
run:

``` bash
javac DigitalCricket.java
```

### Run

``` bash
java DigitalCricket
```

## 💻 Example Gameplay

``` text
==========================> WELCOME TO THE GAME OF DIGITAL CRICKET <===========================

Rules for the game are as follows:

1) User have to enter any number between 1 and 6
2) If both the numbers match then batsman will be considered out.
3) If the number doesn't match then the batsman's number will be added to the score.

ENTER YOUR NAME(Max 10 Char): DIVYANSH

-----------------------------------------> TOSS TIME <-----------------------------------------

Enter a toss(H/T): H

DIVYANSH Won The Toss!

Enter your Choice:
1. Bat(1)
2. Bowl(2)
```

The actual output will vary because the computer's toss and
batting/bowling numbers are randomly generated.

## ✨ Key Implementation Details

### Random Computer Decisions

The computer uses Java's `Random` class to generate:

-   Toss results
-   Batting numbers
-   Bowling numbers
-   Batting/bowling choice after winning the toss

### Input Validation

The program validates:

-   Toss input (`H` or `T`)
-   Batting/bowling numbers from 1 to 6
-   Bat/bowl choice
-   Play-again choice

### Player Name Handling

The program accepts the player's name, limits it to a maximum of 10
characters, and converts it to uppercase for display.

## 🎯 Learning Outcomes

This project demonstrates practical use of:

-   Java syntax and control flow
-   Methods and modular programming
-   `Scanner` for user input
-   `Random` number generation
-   `while` loops
-   Conditional statements
-   Input validation
-   Variables and score management
-   Breaking a larger program into reusable methods
-   Building an interactive console application

## 🚀 Possible Future Improvements

The current project is a simple console-based implementation. It could
be extended with:

-   Graphical User Interface (GUI)
-   Better object-oriented design using separate `Player`, `Computer`,
    `Match`, and `Scoreboard` classes
-   Configurable number of overs
-   Multiple wickets
-   Match statistics
-   Persistent score/history
-   Difficulty levels
-   Sound and visual effects
-   Multiplayer support
-   Web-based version

## 👨‍💻 Author

**Divyansh Gupta**

B.Tech Computer Science & Engineering\
Oriental College of Technology, RGPV\
Bhopal, Madhya Pradesh, India
