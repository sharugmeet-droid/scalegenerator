# Scale Generator – Kotlin Program

## 📌 Overview
This project is a **Musical Scale and Chord Generator** written in Kotlin.
It helps musicians and composers generate:

- 🎵 Major scales
- 🎶 Minor scales
- 🎸 Basic chords (Major, Minor, Diminished, Augmented)

---

## 🎼 Musical Theory Basics

### Notes Used
C, C#, D, D#, E, F, F#, G, G#, A, A#, B

### Major Scale Pattern
2 – 2 – 1 – 2 – 2 – 2 – 1

### Minor Scale Pattern
2 – 1 – 2 – 2 – 1 – 2 – 2

### Chord Intervals
- Major → Root + 4 + 3
- Minor → Root + 3 + 4
- Diminished → Root + 3 + 3
- Augmented → Root + 4 + 4

---

## ▶ How to Run

### Requirements
- Kotlin
- JVM

### Compile
```bash
kotlinc ScaleGenerator.kt -include-runtime -d Scale.jar
