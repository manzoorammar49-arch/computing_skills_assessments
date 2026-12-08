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


## Q3: Complete the truth table for the light system based on your Boolean expression.

### Answer 3

**Table 1: Truth table for the smart lighting system**

| P | D | S |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

The truth table shows that the light (S) is only on (1) when both P **AND** D are 1. Only 1 out of the 4 combinations turns the light (S) on (1).
### Verification using Python

The truth table was verified using [Task_1_Q3_table.py](Task_1_Q3_table.py).

![Python truth table output](python_truth_table.png)

The output matches Table 1, which confirms that the truth table is correct.


---

## Q4: Explain what happens when the classroom is empty, but the room is dark. Justify your answer using the Boolean expression or the truth table.

### Answer 4

When classroom is empty P = 0 and the room is dark D = 1

**Boolean expression:**

```
S = P * D = 0 * 1 = 0
```

This matches the second row of Table 1.

It means the light will remain off as both conditions are not true (1). I used an AND gate hence the light will remain off.

### Explanation

This is the correct behaviour as the lights remain off when either P or D is (0). This helps save energy as when no one is using the room there is no need for a light.

---

## Evaluation

The works well because it only turns the lights on when someone is in the room and it is dark, which saves energy. However, it has some problems. If someone sits very still, the sensor might not detect them, and the lights could turn off. There is also no switch to turn the lights on by hand. To counter this, a manual switch could be added so people can control the lights themselves.