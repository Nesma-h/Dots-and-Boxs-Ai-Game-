# 🎮 Dots and Boxes - 3D AI Edition

A premium, feature-rich implementation of the classic **Dots and Boxes** game. Built with **Python** and **Pygame**, this version integrates a powerful AI engine, smooth animations, and a modern UI.

---

# 🌟 Key Features

## 🤖 Smart AI Engine
- Powered by **Minimax Algorithm**
- Enhanced with **Alpha-Beta Pruning**
- Adaptive difficulty (Easy – Medium – Hard)

## 🎮 Game Modes
- Human vs Human
- Human vs AI
- AI vs AI

## 🎨 Visuals & UI
- Glassmorphism UI
- 3D depth shading
- Smooth animations
- Custom backgrounds & icons

## ⚙️ Customization
- Player name support
- Dynamic board scaling

---

## 🔧 Setup File (Project Structure)
```text
.
├── main.py
├── background.jpg
├── game_bg.png
├── gameoverBG.jpg
├── HelpBG.png
├── home_icon.png
├── exit_icon.png
└── help_icon.png
```

---

# 🛠️ Install Game

## 1️⃣ Check Python
```bash
python --version
```

##2️⃣ Install Pygame
```bash
Copy code
pip install pygame
```


## ▶️ Run Game
```bash
Copy code
python main.py
```


## 🕹️ How To Play
Choose game mode (Human / AI)
Players take turns drawing lines
Completing a square = point + extra turn
Player with most boxes wins 🎉


## 🧠 Technical Architecture
AI Logic
Minimax decision making
Alpha-Beta optimization
Smart move evaluation
Game State Handling
Matrix-based line tracking
Box ownership detection
Turn-based system management
UI Rendering
Transparent UI overlays
Centered responsive board
Clean animations

## 🎛️ In-Game Controls
Icon	Function
🏠	Home – return to menu / restart
❓	Help – show instructions
❌	Exit – quit game

## 📝 License
This project is open-source and free for educational use.
