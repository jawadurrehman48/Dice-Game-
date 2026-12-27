# Digital Dice

A digital dice circuit designed and simulated in Proteus for a Digital Logic Design course. Press the button and a 7-segment display shows a number from 1 to 6.

![Digital dice circuit in Proteus](A.png)

## How it works

1. A **555 timer** generates clock pulses.
2. Pressing the **button** sends the pulses to a **4017 counter**.
3. **Diodes** convert the counter's output for the **7447 decoder**.
4. The decoder drives a **7-segment display**, which shows the number when the button is released.

## Components

| Component | Role |
|---|---|
| 555 timer | Clock pulses |
| CD4017 | Decade counter |
| 74LS47 | BCD to 7-segment decoder |
| 7-segment display (common anode) | Shows the number |
| Push button, diodes, resistors, capacitors | Input and supporting parts |

## Open it

1. Clone the repository:
   ```bash
   git clone https://github.com/jawadurrehman48/Dice-Game-.git
   ```
2. Open `main.pdsprj` in Proteus and run the simulation.

The truth table, K-maps and logic diagrams are in `DLD Project Report.pdf`.

## Team

- Romina Nadeem
- [Jawad Ur Rehman](https://github.com/jawadurrehman48)
- Hafsa Shahzad
- Tayaba
