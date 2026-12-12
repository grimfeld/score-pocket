# Score Pocket

A pocket scorekeeper: it tracks each player's running score during a game played at the table.

## Language

**Player**:
A participant in the current game, with a name and a **Score**.

**Score**:
A **Player**'s current running total.
_Avoid_: Points, counter, total

**Default Score**:
The **Score** every **Player** starts at, and returns to on a **Reset**. Not always zero (for example, 20 for health points).
_Avoid_: Starting score, initial value

**Reset**:
Putting every **Player**'s **Score** back to the **Default Score**. Players, their names and the settings are kept.
_Avoid_: New game, reset game, clear
