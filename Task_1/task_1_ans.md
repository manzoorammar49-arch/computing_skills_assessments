# Task 1: Smart Room Lighting System

## Scenario
A university classroom is equipped with an automatic lighting system. The system uses two input signals:

- **P = 1:** At least one person is present in the classroom. If the classroom is empty, P = 0.
- **D = 1:** The room is dark. If the room is not dark, D = 0.

The lighting system is designed to switch on the lights only when at least one person is present **AND** the room is dark.

---

## Q1: Write a Boolean expression to represent the lighting system. Use S to represent the output.

### Answer 1

```
                                S = f(P, D) = P * D
```

### Variables

| Symbol | Meaning |
|--------|---------|
| **P** | Presence input. 1 = at least one person in the room, 0 = room empty |
| **D** | Darkness input. 1 = the room is dark, 0 = the room is not dark |
| **\*** | AND |
| **S** | Output (the lights). Lights are ON (S = 1) when there is at least one person in the room and the room is dark. Lights are OFF (S = 0) when there is no one in the room or the room is not dark. |

### Why AND

I used AND because both of the conditions need to be met (must be true/1) in order for the light to be turned on. If only one of the conditions are met the light stays off (0). If OR would be used, only one condition would be needed for the lights to be turned on (S = 1). The lights could turn on when no one is in the room wasting electricity, or the lights could be turned on when there is external sources e.g. sunlight, again wasting resources. This is why I believe AND is the correct choice here.

## Q2: Draw a logic diagram to represent the lighting system.
### Answer 2

![Logic Diagram](logic_diagram.png)

The Diagram shows  2 inputs P(Person Present) and D(Dark) they both go in the  AND gate and one output comes out S (Lights on) is only 1 when  P and D  are 1  which matches the expression  S = P*D