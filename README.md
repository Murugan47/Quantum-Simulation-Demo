# Quantum Simulation Demo

A small interactive simulation that compares a **quantum computer** and a **traditional computer** by racing them across a bridge, built with the [Godot Engine](https://godotengine.org/).

<p align="center">
  <a href="https://murugan47.github.io/Quantum-Simulation-Demo/">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Play%20the%20Demo-56d7ff?style=for-the-badge&logoColor=black" alt="Play the Demo" height="48">
  </a>
</p>

<p align="center"><em>Runs right in your browser, no install needed.</em></p>

---

## About

Two tracks run side by side, each with a character (Tung Tung Tung Sahur) who has to cross a bridge from the green flag to the red flag. Every time he reaches the red flag he is sent back to the start and a completion is counted.

- **Quantum Computer:** crosses at a steady, constant speed.
- **Traditional Computer:** crosses at a slower, uneven speed that changes randomly as it goes.

A live scoreboard shows how many completions each side has made and the percentage difference in performance between them. You can speed up the simulation (up to 500x) to see the gap grow over many runs.

As the traditional character crosses, the bridge shows **stress**: the triangles of the truss glow from red to amber based on how close he is, and fade back to red as he moves away.

## Controls

| Control | What it does |
| --- | --- |
| **Speed slider** | Sets the simulation speed from 0 to 500x |
| **Increase +1 / Decrease -1** | Nudges the speed up or down by one step |

The simulation starts paused at speed 0, so press **Increase** or drag the slider to start it.

## Credits

- Built with [Godot Engine](https://godotengine.org/).
- Font: [Poppins](https://fonts.google.com/specimen/Poppins), licensed under the SIL Open Font License.
