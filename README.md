# Arduino Mini Projects

Smaller embedded projects built while learning Arduino:

- **Smart Temperature Control System**
- **Traffic Light System**
- **Cookie Thief Alarm**
- **LCD Display with Arduino**
- **Motor ON/OFF Using Transistor**

## How they work
```mermaid
flowchart LR
    subgraph Temperature control
    T1[Temperature sensor] --> T2[Arduino] --> T3[Relay module] --> T4[Controlled device]
    end
    subgraph Traffic light
    L1[Arduino] --> L2[Red, yellow and green LEDs]
    end
    subgraph Cookie thief alarm
    C1[Sensor] --> C2[Arduino] --> C3[Alarm]
    end
    subgraph LCD display
    D1[Arduino] --> D2[LCD]
    end
    subgraph Motor on and off
    M1[Arduino pin] --> M2[Transistor] --> M3[DC motor]
    end
```

_This diagram was drawn for this README to show how the project works. Photos of the real build are coming soon._

## Tech stack
Arduino, Embedded C/C++, LCD, 4x4 keypad, relay modules, transistors, sensors

## Repository contents
Sketches and photos for each project will be added here.
