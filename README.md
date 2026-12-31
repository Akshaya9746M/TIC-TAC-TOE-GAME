# 🎮 Tic Tac Toe Game Using Python

## 📌 Project Overview

Tic Tac Toe is a simple, interactive, two-player game developed using Python. The game is played between two players, where one player uses **X** and the other player uses **O**.

The game consists of a 3 × 3 board with nine available positions. Players take turns selecting their positions on the board. The first player to place three matching symbols in a horizontal, vertical, or diagonal direction wins the game.

If all nine positions are filled without any player achieving a winning combination, the game ends in a draw.

This project demonstrates the practical implementation of Python programming concepts, including functions, lists, loops, conditional statements, user input handling, and game logic.

## 🎯 Project Objectives

- Develop a two-player Tic Tac Toe game using Python.
- Understand list operations and indexing.
- Implement functions for different game operations.
- Apply conditional statements and loops.
- Identify winning combinations using logical conditions.
- Handle invalid user inputs and occupied positions.

## ✨ Features

- **Two-Player Gameplay:** Supports two players, X and O.
- **3 × 3 Game Board:** Provides nine positions for players.
- **Automatic Turn Switching:** Alternates between Player X and Player O.
- **Input Validation:** Checks whether the entered position is valid.
- **Position Availability Check:** Prevents players from selecting an already occupied position.
- **Winner Detection:** Identifies horizontal, vertical, and diagonal winning combinations.
- **Draw Detection:** Detects when the board is full without a winner.
- **Console-Based Interface:** Displays the game board and results in the terminal.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- VS Code

## 🧠 Python Concepts Implemented

| Concept | Application |
|---|---|
| Lists | Stores the nine board positions |
| Functions | Organizes game operations |
| While Loop | Repeats gameplay until the game ends |
| For Loop | Checks winning combinations |
| If-Else Statements | Handles game conditions |
| Input Function | Collects player positions |
| Try-Except | Handles invalid numeric input |
| List Indexing | Updates selected board positions |
| Conditional Logic | Identifies winners and draws |

## ⚙️ Game Implementation

The project is developed using the following functions:

### 1. Initialize Game Board

A list containing nine empty spaces is created to represent the 3 × 3 game board.

```python
board = [" " for i in range(9)]
```

### 2. Display Board

The `display_board()` function displays the current game board in a structured format using rows and columns.

### 3. Check Winner

The `check_winner()` function checks all eight possible winning combinations:

- Three horizontal combinations.
- Three vertical combinations.
- Two diagonal combinations.

The function returns `True` when a player achieves a winning combination; otherwise, it returns `False`.

### 4. Play Game

The `play_game()` function manages the complete gameplay process:

- Starts with Player X.
- Accepts player input.
- Validates the selected position.
- Updates the board.
- Checks for a winner or draw.
- Switches turns between X and O.

## 🏆 Winning Conditions

A player wins when three matching symbols appear in any of the following combinations:

**Horizontal:**
- Top row: 1, 2, 3
- Middle row: 4, 5, 6
- Bottom row: 7, 8, 9

**Vertical:**
- First column: 1, 4, 7
- Second column: 2, 5, 8
- Third column: 3, 6, 9

**Diagonal:**
- 1, 5, 9
- 3, 5, 7

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd tic-tac-toe
```

### Step 3: Open the Notebook

Open `tic_tac_toe.ipynb` using Jupyter Notebook, JupyterLab, or VS Code.

### Step 4: Run the Code

Execute the code cells to start the game.

### Step 5: Play the Game

Enter a position between 1 and 9 when prompted.

Players take turns selecting positions until one player wins or the game ends in a draw.

## 🎮 Sample Game Output

```text
  |   |  
--+---+--
  |   |  
--+---+--
  |   |  

Player X, choose position (1-9): 1

X |   |  
--+---+--
  |   |  
--+---+--
  |   |  

Player O, choose position (1-9): 5

X |   |  
--+---+--
  | O |  
--+---+--
  |   |  
```

*The game continues with alternating player turns.*

## 📂 Project Structure

```text
Tic-Tac-Toe/
│
├── tic_tac_toe.ipynb
│
└── README.md
```

## 🚀 Future Enhancements

- Add a graphical user interface using Tkinter.
- Implement a single-player mode against the computer.
- Add a score-tracking system.
- Provide an option to restart the game.
- Add difficulty levels for computer gameplay.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Building a functional game using Python.
- Understanding functions and list manipulation.
- Implementing logical conditions.
- Handling user input and invalid entries.
- Developing problem-solving and programming skills.

## 👩‍💻 Author

**Akshaya M**

Python Programming | Artificial Intelligence Learner

---

⭐ If you find this project useful, feel free to star the repository!
