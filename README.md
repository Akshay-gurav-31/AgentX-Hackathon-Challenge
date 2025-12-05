# AgentX-Hackathon-Challenge
# Dynamic Resource Optimization Agent

## 🚀 Project Overview

This project is a sophisticated interactive visualization of a **Deep Q-Network (DQN) Reinforcement Learning Agent** designed to optimize resource allocation in a warehouse grid environment. The agent autonomously learns to navigate, pick up tasks, and deliver them to designated locations while avoiding obstacles.

## ✨ Key Enhancements & Features

We have significantly upgraded the application to ensure a premium, professional, and seamless user experience:

### 1. 🖥️ Compact Single-Page Layout (Zero Scroll)
- **Optimized Interface**: The entire application interface has been meticulously re-engineered to fit perfectly within a single desktop screen (`100vh`).
- **Responsive Design**: Components automatically adjust their size to fill the available space, eliminating the need for scrolling and providing a dashboard-like experience.
- **Vertical Legend**: The legend has been repositioned to a vertical layout on the right side of the grid, optimizing horizontal space and improving readability.

### 2. 📈 Real-Time Learning Progress Graph
- **Live Data Visualization**: The "Learning Progress" chart now updates in real-time from the very first episode. You no longer need to wait for an episode to finish to see the data.
- **Instant Feedback**: We enabled data point rendering (`dots`) on the area chart, ensuring that even the initial single data point is clearly visible, providing immediate visual feedback on the agent's performance.

### 3. 🧠 Smarter Agent Logic (No Dummy Mode)
- **Obstacle Avoidance**: The agent's decision-making logic has been enhanced with a heuristic obstacle avoidance system.
- **Intelligent Navigation**: Instead of blindly moving towards a target, the agent now actively scans for obstacles and chooses alternative paths, preventing it from getting stuck against walls or objects.

### 4. 🎨 Clean & Professional Branding
- **De-branded**: All external branding references (e.g., "Lovable") have been completely removed from the codebase, configuration files, and metadata.
- **Custom Identity**: The project now stands with its own unique identity as a "Dynamic Resource Optimization Agent".

## 🛠️ Technical Stack

- **Frontend**: React, TypeScript, Vite
- **Styling**: Tailwind CSS, Shadcn UI
- **Visualization**: Recharts (for analytics), Custom SVG Grid
- **Icons**: Lucide React

## 🚦 Getting Started

Follow these steps to run the project locally:

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Start the Development Server**:
    ```bash
    npm run dev
    ```

3.  **Open in Browser**:
    Navigate to `http://localhost:8080` to view the simulation.

## 🎮 How to Use

1.  **Controls**: Use the control panel on the right to **Start**, **Pause**, or **Reset** the simulation.
2.  **Speed**: Adjust the simulation speed using the slider (Fast to Slow).
3.  **Observation**: Watch the agent (Blue Bot) pick up tasks (Yellow Packages) and deliver them to destinations (Green Pins).
4.  **Analytics**: Monitor the "Learning Progress" chart to see how the agent's reward score improves over time as it learns more efficient paths.

---

*Developed with a focus on performance, aesthetics, and user experience.*
