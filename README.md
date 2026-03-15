# SnakeInJava

A simple Snake Game built in Java using Swing.

## Features

- Keyboard controls using the arrow keys
- Real-time game loop with smooth movement
- Score tracking based on apples eaten
- Collision detection for walls and snake body
- Game over screen with final score display

## Technologies Used

- Java
- Java Swing
- AWT event handling

## How to Run

1. Compile the source files:

```bash
javac src/*.java
```

2. Run the game:

```bash
java -cp src SnakeGame
```

## Controls

- `Up Arrow` - Move up
- `Down Arrow` - Move down
- `Left Arrow` - Move left
- `Right Arrow` - Move right

## Project Structure

- `src/SnakeGame.java` - Entry point of the application
- `src/GameFrame.java` - Main game window
- `src/GamePanel.java` - Game logic, rendering, controls, and collision handling

## Description

This project recreates the classic Snake Game in a desktop Java application. The player controls the snake with the keyboard, collects apples to increase the score, and avoids collisions with the walls or the snake's own body.
