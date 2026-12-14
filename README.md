# IR-Based Proximity Detector with 3-Level LED Indication

Student: N Zungu - 22406915
Module: Electronics Circuit Design - 2025 Semester 1

## What it does

This circuit senses how close an object is using reflected infrared light. It does not use a microcontroller or code. It is pure analogue electronics.

- Green LED: Object is far. When there is no object or the object is far away, only a small amount of IR light is reflected back, so the green LED turns on.
- Orange LED: Object is at medium distance. When the object moves closer, more IR light is reflected back, so the orange LED turns on.
- Red LED: Object is very close. When the object is very close, a lot of IR light is reflected back, so the red LED turns on.

## How it works

The IR LED sends out infrared light. The light hits an object and reflects back to the IR receiver. The closer the object is, the more light is reflected. The receiver changes this light into a voltage. That voltage is compared to three different levels. Each level turns on one LED.

## Distances

- Far, more than 30cm: Green LED on
- Medium, 15 to 30cm: Orange LED on
- Close, less than 15cm: Red LED on

## Parts used

- IR LED
- IR receiver
- LM324 op-amp
- 3 transistors
- Green, Orange and Red LEDs
- Resistors, potentiometers, capacitors
- 9V battery or 5V supply

## PCB

Designed in Proteus ARES. Single-sided board. Labelled N ZUNGU - 22406915. LEDs are at the bottom so they are easy to see. IR receiver is at the top-right so it does not pick up direct light from the transmitter.

## What I learned

- How IR reflection changes with distance
- How to use op-amps as comparators
- How to set levels with resistors
- How to lay out a PCB so the sensor works properly
