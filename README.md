# 🪨 Stone Paper Scissors

A simple browser-based Stone Paper Scissors game where you can play against the computer. Built using HTML, CSS and Vanilla JavaScript, with a hand-drawn paper-inspired design.

## 💡 Project Idea

The idea behind this project was to build an interactive version of the classic Stone Paper Scissors game. The player competes against the computer, which randomly selects one of the three moves.

The game tracks wins, losses and ties and allows players to continue playing unlimited rounds.

## ✨ Features

- **Classic Gameplay:** Play Stone, Paper or Scissors against the computer.
- **Random Computer Choice:** The computer randomly selects a move.
- **Live Score Tracker:** Tracks player wins, computer wins and ties.
- **Round Result:** Displays whether the player won, lost or tied.
- **Reveal Animation:** The computer's choice appears after a short shaking animation.
- **Reset Scores:** Reset the scores and clear the displayed choices.
- **Interactive Buttons:** Select your move using the on-screen buttons.
- **Paper-Inspired Design:** Custom colours, typography and styling.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Game structure and elements |
| CSS3 | Styling, layout and animations |
| JavaScript | Game logic, random choices and score tracking |

No external frameworks or libraries are required.

## 📁 Project Structure

```text
Stone-Paper-Scissor/
│
├── assets/
│   └── screenshots/
│       ├── game-screen.png
│       ├── reset_game.png
│       └── score.png
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## ⚙️ How It Works

### 1. Player Selection
The player selects Stone, Paper or Scissors using the corresponding button.

### 2. Computer Selection
JavaScript randomly selects one of the three choices using `Math.random()`.

### 3. Winner Detection
The `judge()` function compares the player's choice with the computer's choice.

The winning rules are:

- Stone beats Scissors.
- Paper beats Stone.
- Scissors beats Paper.

If both choices are the same, the round is a tie.

### 4. Score Update
Based on the result, the corresponding score is increased and displayed on the page.

### 5. Reset
The reset button sets all scores to zero and clears the displayed choices and result message.

## 🎮 Game Controls

| Action | How to use |
|---|---|
| Choose Stone | Click the 🪨 button |
| Choose Paper | Click the 📄 button |
| Choose Scissors | Click the ✂️ button |
| Reset Scores | Click the Repeat Scores button |

The choice buttons are temporarily disabled while the computer's choice is being revealed.

## 🧩 Problems and Implementation Challenges

Some parts of the implementation required careful handling:

- **Winner Detection:** Creating a comparison system that correctly handles all possible combinations.
- **Random Selection:** Making the computer randomly select one of the three choices.
- **Score Management:** Maintaining separate scores for wins, losses and ties.
- **Round Timing:** Preventing multiple selections while the computer's choice is being revealed.
- **UI Updates:** Keeping the displayed choices, result message and score tracker synchronised with the game state.

## 🎨 Customization

The project can be customised by:

- Changing colours and fonts through CSS variables.
- Modifying background gradients and the paper-inspired appearance.
- Changing the emojis used for each choice.
- Adjusting the delay before the computer's choice is revealed.
- Modifying result messages and animation styles.

## 🚀 Getting Started

No dependencies, build tools or server configuration are required.

### Prerequisites

- A modern web browser such as Chrome, Firefox, Edge or Safari.
- Git (only if you want to clone the repository).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/srisabari843-hub/Stone-Paper-Scissor.git
```

**2. Navigate to the project directory**

```bash
cd Stone-Paper-Scissor
```

**3. Run the game**

Open `index.html` in any modern web browser.

Alternatively, open the project in VS Code and use the Live Server extension.

## 📸 Screenshots

### Main Game Interface

![Stone Paper Scissors Game](assests/screenshots/game-screen.png)

### Reset Game

![Reset Game](assests/screenshots/reset_game.png)

### Score Tracker

![Score Tracker](assests/screenshots/score.png)

## 🌐 Browser Support

The game is intended to work in modern browsers, including:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

## 🤖 AI Disclosure

[Add an honest explanation of whether and how AI tools were used during development.]

## 👨‍💻 Developer

**SRISABARI S**

Bannari Amman Institute of Technology

GitHub: [srisabari843-hub](https://github.com/srisabari843-hub)

---

Thanks for checking out my project!
