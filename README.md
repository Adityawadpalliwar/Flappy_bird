# Flappy Bird on 8×8 LED Matrix using 8051

## Overview
This project is a hardware implementation of the classic **Flappy Bird** game using the **8051 microcontroller**, an **8×8 LED matrix**, and an **LCD display**. The game was developed entirely in **8051 Assembly Language**, focusing on low-level hardware control, efficient memory management, real-time display multiplexing, and embedded game logic.

The player controls a bird using a push button while avoiding randomly generated obstacles moving across the LED matrix. The system includes collision detection, score tracking, LCD interfacing, and timer-based obstacle randomization.

---

# Features

- Real-time Flappy Bird gameplay
- 8×8 LED matrix graphics rendering
- Bird movement with gravity simulation
- Push-button flap control
- Dynamic obstacle generation
- Collision detection system
- LCD-based score display
- Non-blocking delay implementation
- Timer-driven pseudo-random obstacle generation
- Full implementation in 8051 Assembly Language

---

# Hardware Components

| Component | Description |
|---|---|
| 8051 Microcontroller | Main controller |
| 8×8 LED Matrix | Game display |
| 16×2 LCD | Score and messages |
| Push Button | Bird control input |
| 555 Timer IC | Random obstacle generation |
| Resistors & Driver Circuitry | LED matrix interfacing |
| Power Supply | 5V regulated supply |

---

# System Architecture

The game operates using a memory-mapped display structure:

| Memory Address | Purpose |
|---|---|
| 60H – 67H | LED matrix obstacle map |
| 68H | Bird position |
| 69H – 6AH | Non-blocking delay counters |
| 70H | LCD delay counter |
| 71H – 72H | Score storage (BCD format) |

The LED matrix is refreshed using rapid column multiplexing to create a stable visual display.

---

# Working Principle

## 1. Display Rendering
The LED matrix is continuously scanned column-by-column using:
- `P0` for column selection
- `P2` for row data output

The bird and obstacle data are combined in software before rendering.

---

## 2. Bird Movement
The bird position is stored as a one-hot row mask:
- Button press → bird moves upward
- No input → bird falls downward due to gravity simulation

Movement is implemented using bitwise rotate operations.

---

## 3. Obstacle Generation
Obstacles are generated dynamically using:
- Timer0 configured in counter mode
- External 555 timer pulses for pseudo-random behavior

Obstacle patterns are inserted into the rightmost column and shifted left across the display.

---

## 4. Collision Detection
Collision occurs when:
- Bird position overlaps with obstacle bits in the first column

This is checked using bitwise AND operations.

---

## 5. Scoring System
The score increments whenever the bird successfully passes an obstacle.

Features:
- BCD-based score storage
- Live LCD score updates
- Automatic carry handling

---

# Software Features

## Non-Blocking Delay System
Traditional delays freeze the CPU and break LED multiplexing.  
To solve this, a custom non-blocking delay system was implemented.

### Working:
- Delay function continuously updates counters
- Returns:
  - `0xFF` when delay period expires
  - `0x00` otherwise

This allows:
- Smooth display refresh
- Simultaneous gameplay execution
- Responsive controls

---

# Key Functions

| Function | Purpose |
|---|---|
| `UPDATEDISPLAY` | Refresh LED matrix |
| `SHIFTDISPLAYLEFT` | Move obstacles |
| `UPDATEBIRD` | Handle bird motion |
| `CHECKCOLLISION` | Detect crashes |
| `CREATEOBSTACLE` | Generate obstacles |
| `RUNRANDOMIZER` | Create pseudo-random patterns |
| `PRINTSCORE` | Update LCD score |
| `DELAY1` | Non-blocking timing |
| `LCDINITIALIZATION` | LCD setup |

---

# Technical Concepts Used

- Embedded Systems Programming
- 8051 Assembly Language
- LED Matrix Multiplexing
- Bitwise Operations
- Timer/Counter Programming
- LCD Interfacing
- Real-Time Systems
- Memory-Mapped Graphics
- Hardware Interrupt Concepts
- Digital Electronics

---

# Challenges Faced

### Smooth LED Matrix Refresh
Continuous refreshing was necessary to prevent flickering.

### Real-Time Gameplay
Blocking delays caused gameplay lag and display instability.

### Efficient Memory Usage
The entire game logic and display system had to fit within limited internal RAM.

### Random Obstacle Generation
Pseudo-random obstacle creation was achieved using external timer pulses and counter values.

---

# Learning Outcomes

Through this project, I gained hands-on experience in:
- Low-level embedded programming
- Real-time system design
- Hardware-software integration
- Memory optimization
- Display multiplexing
- Timer and counter operation
- Assembly language programming
- Digital circuit interfacing

---

# Future Improvements

- Variable difficulty levels
- Sound effects using buzzer
- Higher resolution display
- Interrupt-driven architecture
- EEPROM high-score storage
- Improved obstacle generation algorithms
- Multiplayer or wireless control

---

# Screenshots / Demonstration
<img width="2286" height="1402" alt="image" src="https://github.com/user-attachments/assets/ce031a86-2c50-47f1-9105-df7d82a646b5" />
<img width="2299" height="1410" alt="image" src="https://github.com/user-attachments/assets/c08c9bb4-42b5-420b-9cc8-af6adace00d3" />
<img width="2290" height="1397" alt="image" src="https://github.com/user-attachments/assets/5d6fd4d8-fe41-4466-b5b6-db9dc7947f54" />





---

# Author

**Abhinav Krishna Binoy**  
Electronics and Communication Engineering , NITT

**Aditya Wadpalliwar**  
Electronics and Communication Engineering , NITT

