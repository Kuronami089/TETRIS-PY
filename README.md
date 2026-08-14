# 🎮 Tetris Python Game (TETRIS-PY)

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.0%2B-green?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

A sleek, lightweight, modern implementation of the classic **Tetris** arcade game built with **Python** and **Pygame**. Featuring crisp block graphics, smooth tetromino controls, real-time collision detection, line clearing mechanics, dynamic difficulty scaling, and a next-piece preview panel.

---

## 🌟 Key Features & Mechanics

- **Classic 7 Tetromino Shapes**: Full support for `I`, `Z`, `S`, `L`, `J`, `T`, and `O` shape geometries with authentic rotation matrices.
- **Hard Drop & Soft Drop**: Instantly slam pieces to the grid floor using **Spacebar** or soft-drop piece-by-piece using the **Down Arrow**.
- **Dynamic Difficulty & Leveling**: Drop speed automatically accelerates as your score increases (level upgrades every 10 cleared lines).
- **Next Piece Preview**: Dedicated control panel area showing incoming tetrominoes so players can plan ahead.
- **Frameless Window Display**: Modern borderless UI design (`pygame.NOFRAME`) rendered over an elegant deep-purple grid aesthetic (`#1F194C`).
- **Game Over & Quick Restart**: Clean game-over modal overlay allowing instant restart (`R`) or exit (`Q` / `Esc`).

---

## 🕹️ Controls & How to Play

| Key | Action | Description |
| :--- | :--- | :--- |
| `⬅️ Left Arrow` | **Move Left** | Shift active piece left by 1 column |
| `➡️ Right Arrow` | **Move Right** | Shift active piece right by 1 column |
| `⬇️ Down Arrow` | **Soft Drop** | Move piece down faster |
| `⬆️ Up Arrow` | **Rotate** | Rotate tetromino clockwise |
| `Spacebar` | **Hard Drop** | Instantly drop piece to the bottom |
| `R` | **Restart** | Reset board & start a new game |
| `Q` / `Esc` | **Quit** | Close game application |

---

## 🛠️ Tech Stack & Dependencies

- **Language**: [Python 3.8+](https://www.python.org/)
- **Graphics & Game Engine**: [Pygame 2.x](https://www.pygame.org/)
- **Core Standard Libraries**: `random`, `sys`

---

## 📥 Installation & Running Locally

### Prerequisites

Ensure you have **Python 3.8 or higher** installed on your system. Verify by running:

```bash
python --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Kuronami089/TETRIS-PY.git
cd TETRIS-PY
```

### 2. Set Up Virtual Environment (Optional but Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install pygame
```

### 4. Run the Game

```bash
python main.py
```

---

## 📁 Project Structure

```
TETRIS-PY/
├── 1.png           # Block texture asset (Type 1)
├── 2.png           # Block texture asset (Type 2)
├── 3.png           # Block texture asset (Type 3)
├── 4.png           # Block texture asset (Type 4)
├── classes.py      # Core OOP classes (Shape & Tetris game engine)
├── main.py         # Main application entry point & rendering loop
├── main_old.py     # Legacy single-file prototype reference
├── variables.py    # Game constants, window dimensions, colors & asset maps
└── README.md       # Project documentation
```

### File Highlights

- **[`main.py`](file:///C:/Users/Faqih/Documents/antigravity/gh-repos/TETRIS-PY/main.py)**: Initializes Pygame, manages clock tick rates, captures input events, drives freefall mechanics, and renders the game grid, active figures, next-piece preview, score, and level UI.
- **[`classes.py`](file:///C:/Users/Faqih/Documents/antigravity/gh-repos/TETRIS-PY/classes.py)**: Contains the `Shape` class for tetromino matrices/rotations and the `Tetris` class managing grid occupancy, collision detection, row destruction, score keeping, and game-over state.
- **[`variables.py`](file:///C:/Users/Faqih/Documents/antigravity/gh-repos/TETRIS-PY/variables.py)**: Central configuration file defining screen resolution ($300 \times 500$), target FPS ($35$), cell size ($20\text{px}$), color palettes, font styles, and asset texture mappings.

---

## 🎮 Game Architecture Overview

```
                      +-------------------+
                      |      main.py      |
                      |  (Render Loop)    |
                      +---------+---------+
                                |
             +------------------+------------------+
             |                                     |
     +-------v-------+                     +-------v-------+
     |  variables.py |                     |   classes.py  |
     | (Config & Asset|                     | (Shape & Game |
     |  Definitions) |                     |    Engine)    |
     +---------------+                     +---------------+
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).