🎮 GridHunter AI Game

An interactive AI-powered grid survival game built using Python, NumPy, and Reinforcement Learning.

In GridHunter, you control a runner who must collect diamonds and survive against an AI hunter. The AI uses Q-Learning to learn chasing strategies and attempts to catch the player.

🚀 Features

* Interactive 5×5 grid-based game.
* Human vs AI gameplay.
* Three AI difficulty levels:
    * Rookie AI – Random movement.
    * Tactical AI – Trained using 1,500 episodes.
    * Master AI – Trained using 10,000 episodes.
* Q-Learning reinforcement learning algorithm.
* Dynamic diamond collection system.
* Score tracking and survival rewards.
* Live AI Q-value telemetry.
* Interactive movement controls.
* New Game and reset functionality.

🧠 AI Technology

The project uses Q-Learning, a model-free Reinforcement Learning algorithm.

The AI learns movement strategies through:

* Exploration and exploitation.
* Epsilon-greedy action selection.
* Reward-based learning.
* Discounted future rewards.
* Q-table updates.

Reward System

Action	Reward
Catching the player	+50
Moving closer to player	Positive distance-based reward
Each movement step	-1
Surviving 20 turns	+25 bonus
Collecting a diamond	+10 game points

🛠️ Technologies Used

* Python
* NumPy
* IPython Widgets
* Google Colab
* Jupyter Notebook
* Reinforcement Learning
* Q-Learning

📦 Installation

Install the required libraries:

pip install numpy ipywidgets

▶️ How to Run

1. Download the GridHunter.ipynb notebook.
2. Open Google Colab: https://colab.research.google.com/
3. Upload the notebook.
4. Run all cells.
5. Wait for the AI training to finish.
6. Select your preferred AI difficulty.
7. Use the directional buttons to move.
8. Collect diamonds and survive for 20 turns.

🎯 Game Objective

Your objective is to collect diamonds, avoid the AI hunter, and survive for 20 turns.

You earn points by collecting diamonds and receive a survival bonus if you successfully evade the AI.

📊 Learning Purpose

This project demonstrates practical applications of:

* Reinforcement Learning
* Q-Learning
* AI decision-making
* Reward engineering
* State-space representation
* Human vs AI interaction

🔮 Future Improvements

* Smarter AI opponents.
* More complex grid environments.
* Improved Q-Learning strategies.
* Multiple AI agents.
* Different maps and game modes.
* Web-based gameplay interface.

👨‍💻 Author

Roshan Dahal

Student | Artificial Intelligence

GitHub: https://github.com/YOUR-USERNAME

📄 License

This project is licensed under the MIT License.

⸻

⭐ If you find this project interesting, consider giving the repository a star!