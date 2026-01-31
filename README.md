# Digital Calculator with ATMega32

4-function arithmetic calculator implemented using ATMega32 microcontroller, 4x4 keypad, and LCD display.

## Features
- 4-function operations: +, -, ×, ÷
- 16-digit LCD display (16x2)
- 4x4 matrix keypad input
- Floating-point calculations
- Error handling (division by zero)
- Clear and backspace functions

## Hardware Components
- **Microcontroller**: ATMega32 (8-bit AVR)
- **Display**: 16x2 LCD (HD44780 compatible)
- **Input**: 4x4 matrix keypad
- **Power**: 5V DC regulated supply
- **Clock**: 16MHz crystal oscillator
- **Programming**: USBasp programmer


## Pin Configuration
### LCD Connections:
| LCD Pin | ATMega32 Pin | Function |
|---------|--------------|----------|
| RS      | PB0          | Register Select |
| RW      | PB1          | Read/Write |
| EN      | PB2          | Enable |
| D0-D7   | PA0-PA7      | Data Bus |

### Keypad Connections:
| Keypad Row | ATMega32 Pin |
|------------|--------------|
| R1         | PC0          |
| R2         | PC1          |
| R3         | PC2          |
| R4         | PC3          |

| Keypad Column | ATMega32 Pin |
|---------------|--------------|
| C1            | PC4          |
| C2            | PC5          |
| C3            | PC6          |
| C4            | PC7          |

