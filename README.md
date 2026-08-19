# 📦 Efficient Bin Packing using Approximation Algorithm

An interactive and modern web-based implementation of the **Bin Packing Problem** using the **First Fit Decreasing (FFD) Approximation Algorithm**.

The project demonstrates how approximation algorithms can efficiently organize items into bins while reducing wasted space and minimizing the number of bins required.

---

## 🌐 Live Implementation

👉 **[View the Live Website](https://subhashini-13.github.io/Efficient-Bin-Packing-Approximation/)**

---

## 📌 About the Project

The **Bin Packing Problem** is a well-known optimization problem in Computer Science.

Given a collection of items with different sizes and bins with a fixed capacity, the objective is to pack all items using the **minimum possible number of bins** while ensuring that the capacity of each bin is not exceeded.

Since finding the exact optimal solution can be computationally expensive, approximation algorithms can be used to obtain an efficient solution close to the optimum.

---

## 🎯 Project Objective

The main objectives of this project are:

- Understand the Bin Packing Problem
- Demonstrate an Approximation Algorithm
- Implement the First Fit Decreasing technique
- Visualize how items are placed into bins
- Calculate the number of bins used
- Calculate packing efficiency
- Provide an interactive learning experience

---

## ⚡ First Fit Decreasing Algorithm

The project uses the **First Fit Decreasing (FFD)** approximation algorithm.

### How it works:

1. Read all item sizes.
2. Sort the items in decreasing order.
3. Create empty bins.
4. Select each item one by one.
5. Place the item into the first bin where it fits.
6. If the item does not fit into any existing bin, create a new bin.
7. Continue until all items are packed.
8. Return the number of bins used.

---

## 🖥️ Interactive Features

The website provides an interactive **Packing Simulator** where users can:

- 📦 Enter custom item sizes
- 📏 Set bin capacity
- 🚀 Pack items using FFD
- 🎲 Generate random items
- 📊 View the number of bins used
- 🔢 View the total number of items
- 📈 Calculate packing efficiency
- 🎨 Visually observe items inside each bin

---

## 📊 Packing Efficiency

The packing efficiency is calculated using:

```text
Efficiency =
(Total Size of Items / Total Available Bin Capacity) × 100
