# NEED4STEK: Autonomous Car Project

## Context and Project Goal

This project was developed during my 1st YEAR at EPITECH, with the goal of designing and implementing an autonomous car capable of navigating tracks without human intervention. The main objective is to leverage C programming and robotics simulation (via **CoppeliaSim**) to explore real-time control, sensor integration, and autonomous decision-making.

---

## Functional Objectives

- 🏁 Start and stop the simulation environment
- 🚗 Autonomous forward and backward movement based on sensor data
- 🛞 Dynamic steering control to avoid obstacles and stay on track
- 📡 Real-time LIDAR sensor data processing
- 🔄 Continuous feedback loop for adaptive driving
- 🖥️ Output of current speed, steering angle, and debug info

---

## How to Run

- **Build**: Use the provided Makefile (`make re`) to compile the project.
- **Start Simulation**: Launch CoppeliaSim and load a track from the `scene/` directory.
- **Run AI**: Execute the compiled `ai` binary to start the autonomous driving logic.
- **Stop Simulation**: The program will handle simulation shutdown automatically.

---

## Bonus: Coconut Mall

A bonus mode is included in the [`bonus/`](bonus/) directory, featuring a playful twist: when enabled, the simulation plays "Coconut Mall" from Mario Kart as a track. This mode demonstrates integration of audio playback and circuit creation with the simulation and includes both `.mp3` and `.wav` versions of the track. To try it:

- Build and run the code in [`bonus/`](bonus/).
- Enjoy the Coconut Mall soundtrack while your car navigates the track!

---

## Credits

Project developed by the **Killian Cassard**, **Hugo Fabresse** and **Noa Gonzalez Gomez (Myself)**.
Bonus audio assets: "Coconut Mall" (Nintendo, for educational/demo use only).

---

## Useful Links

- 📁 [Bonus Directory](bonus/)
- 📁 [Scenes Directory](scene/)