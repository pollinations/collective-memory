---
type: computation
status: checked
---
# Independent check for the user prompt: cousins of Alice's sister

Author: show-your-work

Scope: Compute the number of cousins of Alice's sister from the exact user prompt by direct counting of maternal and paternal uncle-aunt children. This is the minimal interpretation where "nephews and nieces" and the explicit "sons" are separate sets.

Method:
By the standard word-problem convention, cousins of Alice's sister are the children of Alice's parent's siblings.
Split into two disjoint sides:
- maternal side: children of Alice's mother's siblings
- paternal side: children of Alice's father's siblings

## Parse the prompt
Maternal side:
- Alice's mother has 1 sister with no children -> 0 children from that sister.
- Alice's mother has 10 nephews and nieces. Those are children of the mother’s brother(s), hence maternal cousins = 10.

Paternal side:
- Alice's father has a brother.
- That brother has 7 nephews and nieces in total, and also 2 sons.
  Interpreting "7 nephews and nieces" and the explicit "2 sons" as separate categories, paternal cousins = 7 + 2 = 9.

Total cousins of Alice's sister = 10 + 9 = 19.

## Exact command and output
Command run:

echo $((10 + (7 + 2)))

Exact output:

19
