# Tinkercard-Hello-World

# Arduino LCD Counter System

A professional Arduino-based LCD counter system developed using Tinkercad Circuits.  
This project demonstrates real-time data display on a 16x2 LCD using Arduino UNO and the Adafruit LiquidCrystal library.

---

## 📌 Project Overview

The system displays:

- Static welcome text
- Real-time seconds counter
- LCD backlight blinking effect

This project is ideal for:
- Arduino beginners
- Embedded systems learning
- Tinkercad simulation practice
- IoT and electronics fundamentals

---

## ⚙️ Technologies Used

- Arduino UNO R3
- Tinkercad Circuits
- Embedded C++
- Adafruit LiquidCrystal Library

---

## 🧩 Components Required

| Component | Quantity |
|---|---|
| Arduino UNO R3 | 1 |
| 16x2 LCD Display (I2C) | 1 |
| Jumper Wires | Multiple |

---

## 🖥️ Circuit Functionality

- Initializes LCD display
- Prints welcome message
- Displays increasing seconds counter
- Toggles LCD backlight every 500ms

---

## 💻 Arduino Code

```cpp
#include <Adafruit_LiquidCrystal.h>

int seconds = 0;

Adafruit_LiquidCrystal lcd_1(0);

void setup()
{
  lcd_1.begin(16, 2);
  lcd_1.print("hello world");
}

void loop()
{
  lcd_1.setCursor(0, 1);
  lcd_1.print(seconds);

  lcd_1.setBacklight(1);
  delay(500);

  lcd_1.setBacklight(0);
  delay(500);

  seconds += 1;
}
