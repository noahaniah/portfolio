# Smart meter with electricity theft detection

## Problem
Electricity theft causes losses for service providers and is hard to spot by manual inspection.

## Solution
A smart meter that detects theft and sends the information to the electricity service provider.

## Main parts in the design
- Two Arduino Uno boards
- ACS712 current sensors
- SIM900D GSM module for communication
- LCD displays, buzzer and relay
- Comparator and logic stage (LM324, 74HC386, flip-flop)
- 12 V regulated supplies (transformer, bridge rectifier, 7812)

## Status
Designed and simulated in Proteus 8.

![Proteus schematic](schematic.png)
