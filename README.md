## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | CHARU SURUTHIKA **Reg. No.:** |26019604 |
|---|---|---|---|
| **Date: |4/11/2026 |  / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1202" height="716" alt="image" src="https://github.com/user-attachments/assets/87995780-e2f0-48b9-87cb-419e21962d0b" />
<img width="1217" height="757" alt="image" src="https://github.com/user-attachments/assets/e3bad139-9b9d-43a6-b44b-c8206e486cd7" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1600" height="961" alt="image" src="https://github.com/user-attachments/assets/a526130f-7c27-469b-b2e8-fc1350dfa449" />



## B. CROSS CONNECTION

### Circuit diagram
<img width="1197" height="697" alt="image" src="https://github.com/user-attachments/assets/e0c65824-c39e-4089-b47c-14572f7176d2" />
<img width="1171" height="712" alt="image" src="https://github.com/user-attachments/assets/8c58b3b4-b3e4-421e-a4fc-da5a61f5d248" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection
![Uploading image.png…]()


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

*[ Paste the Proteus direct connection simulation screenshot here ]*

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

*[ Paste the Proteus cross connection simulation screenshot here ]*

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
