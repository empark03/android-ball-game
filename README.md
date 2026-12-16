# Android Ball Game

A sensor-controlled Android mini-game. Tilting the device moves a soccer ball around a playing field.

## Technologies

- **Kotlin** and **Jetpack Compose** — Android application and UI
- **Android Gravity Sensor** — Device tilt input
- **ViewModel** and **StateFlow** — Ball position and reactive UI updates

## Features

- Moves the soccer ball using gravity sensor readings.
- Updates position and velocity using acceleration and elapsed time.
- Keeps the ball within the field boundaries.
- Includes a **Reset** button to return the ball to the center.

## How It Works

`MainActivity.kt` displays the game field and listens for gravity sensor events. `BallViewModel.kt` processes sensor readings and exposes the ball's position through `StateFlow`. `Ball.kt` handles movement calculations, boundaries, and resetting the ball.


