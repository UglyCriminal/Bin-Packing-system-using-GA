# Bin-Packing-system-using-GA
A web-based Bin Packing visualization tool using Genetic Algorithm with 3D rendering and performance comparison against classical heuristics.
# 🧠 Bin Packing using Genetic Algorithm (3D Visualization)

## 📌 Overview

This project demonstrates the solution of the **Bin Packing Problem** using a **Genetic Algorithm (GA)**.
It provides an interactive **web-based visualization** with real-time statistics, 3D rendering, and comparison with classical heuristics.

The goal is to minimize the number of bins required to pack items without exceeding bin capacity.


## 🚀 Features

* 🧬 Genetic Algorithm implementation

  * Tournament / Roulette / Rank selection
  * One-point, Two-point, and Uniform crossover
  * Adaptive mutation rate
  * Elitism (best solutions preserved)

* 📊 Real-time analytics

  * Best, average, and worst fitness tracking
  * Population diversity measurement
  * Evolution progress visualization

* 🧊 3D Visualization (WebGL)

  * Interactive bin representation using Three.js
  * Orbit, zoom, and pan controls
  * Visual overflow detection

* 📈 Performance Comparison

  * First Fit (FF)
  * First Fit Decreasing (FFD)
  * Next Fit (NF)
  * Best Fit (BF)

## 🧪 Problem Statement

The **Bin Packing Problem** is an NP-hard optimization problem where:

* A set of items with given weights must be packed into bins
* Each bin has a fixed capacity
* Objective: minimize number of bins used


## ⚙️ Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Three.js (3D visualization)
* Chart.js (graph plotting)

---

## ▶️ How to Run

### Method 1: Direct

1. Download the project
2. Open `BinPacking.html` in any browser

### Method 2: Using VS Code (Recommended)

1. Open project in Visual Studio Code
2. Install "Live Server"
3. Right-click `index.html` → Open with Live Server

---

## 🌐 Live Demo (GitHub Pages)

After deployment:

```
https://UglyCriminal.github.io/Bin Packing using GA/
```

---

## 📊 Genetic Algorithm Workflow

1. Initialize population (random + greedy seed)
2. Evaluate fitness
3. Select parents
4. Apply crossover
5. Apply mutation
6. Repeat for generations
7. Return best solution

---

## 📉 Fitness Function

Fitness is based on:

* Number of bins used
* Penalty for exceeding capacity

Lower fitness = better solution

---

## 🎯 Key Highlights

* Combines **heuristics + evolutionary computation**
* Includes **adaptive mutation & diversity control**
* Provides **real-time visualization**
* Suitable for **educational and research purposes**

---

## 📚 Future Improvements

* Add multi-dimensional bin packing
* Improve UI responsiveness
* Add export/report functionality
* Integrate backend for large datasets

---

## 👨‍💻 Author

Sumedha choudhary 2024UCM2349
Pallavi sharma 2024UCM2318
Khushi Kumari 2024UCM2389

---

## ⭐ Acknowledgment

This project is developed as part of **Design and Analysis of Algorithms (DAA)** coursework.

---

## 📌 License

This project is for educational purposes.
this is made by these above groups.

