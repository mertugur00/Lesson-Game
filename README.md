# 🪙 Gold Runner 2D

A 2D platformer game developed with Unity and C#, focused on player movement, collectible mechanics, hazard interaction, and score-based gameplay.

The player controls a character whose objective is to collect gold while avoiding dangerous obstacles such as poison zones. The game combines simple platforming mechanics with survival and score progression systems.

---

# 🎮 Gameplay Overview

In **Gold Runner 2D**, the player moves through a 2D environment collecting gold coins to increase their score.

The game includes:

* character movement,
* jumping mechanics,
* collision systems,
* hazard interactions,
* and automatic game restart functionality after failure.

If the player falls into poison or touches dangerous areas, the character burns/dies and the level restarts.

---

# ✨ Features

* 2D character movement system
* Jump mechanics using Unity physics
* Gold collection and scoring system
* Poison hazard system
* Collision detection
* Death and respawn mechanics
* Scene restart functionality
* Basic platformer gameplay loop
* Real-time score tracking

---

# ⚙️ Technical Details

## Player Movement

The movement system was developed using C# scripts and Unity's Rigidbody2D physics system.

The player can:

* move horizontally,
* jump,
* and interact with the environment through physics-based controls.

---

## Jump Mechanic

The jump system uses force-based movement and ground detection to provide responsive player controls.

Key concepts used:

* Rigidbody2D
* gravity handling
* collision checking
* movement constraints

---

## Gold Collection System

Gold objects use trigger collisions to detect player interaction.

When collected:

* the score increases,
* the object disappears,
* and the gameplay progression continues.

---

## Poison & Death Mechanic

Poison areas function as environmental hazards.

When the player touches poison:

* a death/burn sequence is triggered,
* the current run ends,
* and the level restarts automatically.

This system was implemented using collision detection and scene management systems in Unity.

---

## Restart System

The restart mechanic reloads the active scene after player death, creating a continuous gameplay loop.

Concepts used:

* SceneManager
* collision events
* game state reset

---

# 🛠️ Technologies Used

* Unity Engine
* C#
* Unity Physics System
* Rigidbody2D
* Unity Scene Management
* Git & GitHub

---

# 📚 What I Learned

This project helped improve my understanding of:

* 2D game mechanics
* Physics-based movement
* Collision systems
* Scene management
* Gameplay programming
* Object interaction systems
* Score tracking systems

---

# 🚀 Future Improvements

Possible future updates:

* Enemy AI
* Multiple levels
* Sound effects and animations
* Health/life system
* Mobile support
* Save/load system
* Advanced UI and menus

---

# 👨‍💻 Developer

Developed by Mert as a Unity and C# gameplay programming project.
