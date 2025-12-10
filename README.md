# 🔵 Bluetooth & DMA-Based LED Control (STM32 + HC-05)

A lightweight, efficient LED brightness controller built using:

- **HC-05 Bluetooth module**
- **UART RX using DMA (circular mode)**
- **UART IDLE line interrupt**
- **PWM output on STM32**

The MCU receives wireless brightness commands from a mobile phone and updates LED brightness **without blocking the CPU** and with **zero data loss**.

---

## 📌 Overview

This project demonstrates a clean and modern approach to wireless control using STM32:

- **DMA handles all UART RX in the background**
- **IDLE interrupt detects the end of each command**
- **PWM handles LED brightness**
- **Non-blocking architecture → CPU free for other tasks**

The system responds instantly to commands like:

LED ON
LED OFF
LED BRIGHTNESS-50

---

## 🧠 Key Features

### ✔ **DMA-Based UART Reception**
- No polling  
- No blocking interrupts  
- No missed bytes  
- Circular DMA buffer ensures smooth wireless data handling

### ✔ **Bluetooth Command Interface**
Using any phone terminal app, you can send:

| Command | Meaning |
|--------|---------|
| `LED ON` | LED at 100% brightness |
| `LED OFF` | LED at 0% brightness |
| `LED BRIGHTNESS-X` | LED brightness = X% |

### ✔ **PWM Brightness Control**
- TIM3 → PWM output  
- Duty cycle mapped from 0% to 100%  
- Smooth, flicker-free operation

---

## 🔧 Hardware Used

- **STM32F103 (Blue Pill / Nucleo-F103RB)**
- **HC-05 Bluetooth Module**
- 1 × LED + resistor
- Jumper wires

### 📌 **USART Used: USART1**
| Signal | STM32 Pin |
|--------|-----------|
| TX     | **PA9** |
| RX     | **PA10** |

Baud Rate: **9600**

---

## 🧩 Software Architecture

Phone → HC-05 → UART1 RX (DMA)
↓
DMA Circular Buffer
↓
UART IDLE Interrupt
↓
Extract Complete Command
↓
Parse Command
↓
Update PWM Brightness

The MCU itself does almost **no work** — DMA + interrupts handle all communication.

---

## 📝 Example Output

LED ON
LED TURNED ON!

LED BRIGHTNESS-42
BRIGHTNESS SET TO:42

LED OFF
LED TURNED OFF!

---

## 📸 Hardware Setup & Expected Output
![Full Setup](images/Full_Setup.jpg)
![Expected Output](images/Expected_Output.jpg)

---


## 📝 License
This project is licensed under the **MIT License** — feel free to use it in your own projects.

---

## 💬 Author
**Nithin Reddy**  
Adaptive Embedded Systems Developer  
Hyderabad, India  

---
