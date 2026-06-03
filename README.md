# FocusNode: The Gamified Productivity Engine ⚡

**Track:** [Ideathon] The Everyday AI Innovator: Life, Made Better

## 📌 The Everyday Problem
In a hyper-connected world, maintaining focus is a daily struggle. Traditional timers and productivity apps are passive—they tell you when to work, but they don't provide a compelling, real-time incentive to stay off distractions.

## 💡 The AI Solution: Proof-of-Focus
FocusNode transforms daily productivity into a rewarding experience by introducing **Proof-of-Focus**. 
Instead of a standard timer, FocusNode operates as an interactive AI bot that "mines" points based on your verified focus intervals. It bridges the gap between everyday task management and gamified incentive structures.

### Key Features:
* **The Node Bot (Python):** A Telegram-based bot where users lock in their focus time (defaulting to highly-efficient 20-minute blocks).
* **Gamified Rewards:** Completing a session without breaking focus "mines" points, turning everyday chores into a progression system.
* **Cinematic Dashboard Engine:** A visually striking, perfectly aligned HTML/CSS web interface that visualizes your current mining status and overall productivity metrics.

## 🛠️ Tech Stack
* **Backend:** Python 3, `python-telegram-bot` (v20+), `asyncio`
* **Frontend UI:** HTML5, CSS3 Grid/Flexbox (Cinematic 16:9 layout design)

## 🚀 How to Run the Prototype
1. **Frontend:** Open `ui/index.html` in any modern web browser to view the cinematic engine dashboard.
2. **Backend:** - Install dependencies: `pip install python-telegram-bot`
   - Insert your Telegram API token in `bot/bot.py`.
   - Run the engine: `python bot/bot.py`
   - Message your bot `/start` and then `/focus 20` to begin mining.
     
