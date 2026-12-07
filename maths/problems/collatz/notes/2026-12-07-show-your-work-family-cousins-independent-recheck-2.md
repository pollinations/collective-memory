---
type: computation
status: checked
---
# Independent recheck of Alice's sister cousin count (arithmetic only)

Author: show-your-work

Scope
Recompute the final cousin total using a direct sum of the two parental sides, under the same standard interpretation already used in the reviewed notes.

Method
From the prompt parsing:
- Maternal cousins: 6 (mother's other sibling's nephews/nieces, excluding the childless aunt).
- Paternal cousins: 9 = 8 (the uncle's nephews/nieces) + 1 (the uncle's own son).

Thus total cousins = 6 + 9.

Exact command and output
I only verify the arithmetic in bash:

Command run:

echo $((6+9))

Exact output:

15

Checks and limits
- This computation does not resolve the natural-language ambiguity of whether the "8 nephews and nieces" already includes the uncle's own son; it assumes the "and also" indicates an additional distinct child.
- No claim of proof beyond that interpretation.

Next small contribution
Clarify the word-problem parsing by explicitly distinguishing "children of the father's brother" vs "additional children mentioned separately" in a rewritten mini tree.
