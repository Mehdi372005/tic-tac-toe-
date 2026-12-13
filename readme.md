# Tic-Tac-Toe AI

## Overview

An intelligent Tic-Tac-Toe game developed in Python as part of Harvard's CS50 Introduction to Artificial Intelligence with Python.

The project uses the Minimax algorithm to evaluate possible moves and make optimal decisions against a human player.

## Features

- Interactive graphical interface using Pygame.
- Human vs. AI gameplay.
- Optimal decision-making using Minimax.
- Automatic winner and draw detection.
- Ability to play as either X or O.

## Technologies

- Python
- Pygame
- Minimax Algorithm
- Recursive Search

## Installation

### Option 1: Local Installation

Make sure Python is installed on your computer.

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the game:

```bash
python runner.py
```

### Option 2: GitHub Codespaces

This project includes a Dev Container configuration that automatically installs Python 3.13 and Pygame.

1. Open the GitHub repository.
2. Click **Code → Codespaces**.
3. Select **Create codespace on main**.
4. The development environment will be configured automatically.

No manual installation of Python, Pygame, or Docker is required.

**Note:** Running the Pygame graphical interface in Codespaces requires additional graphical environment configuration.

## How It Works

The AI explores possible future game states using recursive search. The Minimax algorithm evaluates each possible outcome:

- `+1`: X wins.
- `-1`: O wins.
- `0`: Draw.

The algorithm selects the optimal move by maximizing or minimizing the expected outcome.

## What I Learned

Through this project, I developed my understanding of:

- Artificial intelligence and adversarial search.
- Recursive algorithms.
- Game state evaluation.
- Optimal decision-making.
- Python data structures.

## Author

Mehdi Aouadi

Computer Science Student at TU Dortmund University.

