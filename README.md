# Cryptocurrency Trading Simulator (C++)
A C++-based cryptocurrency market simulation engine that models an order book system with bid/ask matching, wallet management, and time-based market replay using real historical data.
## Overview
This project is a command-line cryptocurrency trading simulator developed in C++. It processes historical market data from a CSV file and allows users to simulate trading by placing bids and asks in a live order book environment.

The system models core concepts of financial trading systems, including order books, matching engines, wallet management, and time-based market progression.

The application is designed using object-oriented principles, with clear separation between data handling, business logic, and user interaction.

---

## Features

- 📊 Load and process historical market data from CSV  
- 📈 Order book system with bids and asks  
- ⚖️ Matching engine for trade execution  
- 💰 Wallet system for managing currencies  
- ⏱ Time-based simulation (market progresses step-by-step)  
- 🧠 Market statistics:
  - Min / Max prices  
  - Number of bids/asks  
- 🧾 User trading:
  - Place bids (buy orders)  
  - Place asks (sell orders)  
- 🔄 Dynamic portfolio updates after trades  

---

## Technologies Used

- C++  
- STL (vectors, maps, algorithms)  
- File handling (CSV parsing)  
- Object-Oriented Programming  

---

## System Architecture

The application is structured into multiple components:

### 🔹 CSV Reader
Handles parsing of market data from CSV files and converts rows into structured order objects.

### 🔹 Order Book
Stores and manages all market orders.  
Provides:
- Filtering by product and time  
- Price calculations (min/max)  
- Matching engine for trades  

### 🔹 Order Matching Engine
Matches bids and asks based on price conditions:
- Executes trades when bid ≥ ask  
- Handles partial and full order matching  
- Generates completed trades (sales)

### 🔹 Wallet
Tracks user balances across multiple currencies:
- Validates if trades can be executed  
- Updates balances after transactions  

### 🔹 Main Application (MerkelMain)
Acts as the controller:
- Handles user input  
- Displays menu and statistics  
- Manages simulation time progression  

---

## Data

The system uses historical cryptocurrency market data stored in CSV format.
A sample dataset is included in the `data/` folder.

---

## How It Works

1. The program loads market data from a CSV file  
2. The user interacts through a menu-driven interface  
3. The system displays market stats (prices, products)  
4. The user can:
   - Place bids (buy)
   - Place asks (sell)
5. The system matches orders at each time step  
6. The wallet is updated based on successful trades  
7. The simulation progresses to the next timestamp  

---

## How to Run

1. Compile the project using a C++ compiler 

```bash

g++ src/*.cpp -o program
.\program
