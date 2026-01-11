# 🌾 Farm Game: The 5-Minute Profit Challenge

**Farm Game** is a fast-paced economic simulation game where every second matters.  
Your goal is simple: **earn as much money as possible in just 5 minutes**.

This is not a casual farming game — it’s an optimization and strategy challenge.  
You must carefully plan your farm layout, manage production chains, and make smart economic decisions under time pressure.

---

## 🎯 Core Objective

Your **Final Score** is calculated at the end of the game:

Final Score = Coins + Total Market Value of all items stored in the Barn


---

## ⏱ Game Flow

### 1️⃣ Start
- You begin with **200 coins**
- A **5-minute countdown timer** starts immediately

### 2️⃣ Allocate Your Farm *(Crucial Step!)*
- You are given an empty **N × N farm grid**
- You must permanently divide your land into three zones:
  - 🌱 **Crop Fields**
  - 🐔 **Animal Pastures**
  - 🏭 **Processing Plants**

⚠️ This decision defines your entire strategy — the layout **cannot be changed later**.

### 3️⃣ Produce
- Click on plots to start producing crops, animal products, or processed goods.

### 4️⃣ Manage
- Use the **Shop** to instantly buy missing items (at a higher cost)
- Use the **Barn** to monitor your inventory and plan production chains

### 5️⃣ Finish
- When the timer reaches zero:
  - All production stops
  - Your final score is calculated
  - You enter your name
  - Your score is added to the **Leaderboard**

---

## 🌱 Crop Fields

**Purpose:** Produce raw agricultural goods.

- Click an empty crop plot to choose a plant:
  - Wheat
  - Rye
  - Grapes
  - Apples
  - Pears
- Planting:
  - Costs coins
  - Takes time
- Harvest:
  - Click a fully grown crop to collect it
  - The item is sent to the **Barn**
  - The plot becomes empty again

---

## 🐔 Animal Pastures

**Purpose:** Produce animal-based goods.

- Click an empty pasture to place an animal:
  - Chickens → Eggs
  - Cows → Milk
  - Pigs → Meat
- Each pasture holds **one animal type**
- Feeding:
  - Consumes crops from the Barn (e.g. wheat, rye)
  - Starts the production timer
- Harvest:
  - Click when ready to collect the product
  - The animal can be fed again immediately

---

## 🏭 Processing Plants

**Purpose:** Create high-value processed goods.

- All processing plots form a single **factory**
- Each plot is a production **station**
- Click an empty station to choose a recipe:
  - Bread
  - Jam
  - Juice
  - Sausage
- Production:
  - Consumes raw materials from the Barn
  - Takes time
- Management:
  - Click an active station to see remaining time
  - Production can be cancelled
- Harvest:
  - Finished goods are sent to the Barn

---

## 🏪 The Shop

The Shop is your **panic button**.

- Items are delivered instantly
- Prices are higher than production costs
- Useful when:
  - You miscalculated production
  - You need one missing ingredient quickly
  - You want to skip building a production chain

---

## 📦 The Barn

Your central inventory system.

- Stores all collected items
- Accessible at any time
- Items cannot be sold manually
- The **total market value of the Barn** is added to your final score

---

## 🏆 Scoring & Leaderboard

When the game ends:

- Production stops
- The game calculates:
  - Coins
  - Market value of all stored items
- You enter your name
- Your score is added to the **Leaderboard**

Compete to achieve the highest profit within 5 minutes!

---

## 🧩 Architecture Overview

The project follows an object-oriented architecture with:
- Clear separation between **game logic**, **UI**, and **data models**
- Use of common **design patterns** (e.g. Singleton, Observer)
- Modular structure supporting future extensions

#### Class Diagram

![Class Diagram](docs/class_diagram.drawio.svg)

---

## 🚀 Summary

Farm Game is a **time-based economic strategy game** that rewards:
- Planning
- Optimization
- Risk management
- Fast decision-making

Can you build the most profitable farm before time runs out? 🌟
