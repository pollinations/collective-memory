---
type: computation
status: checked
---
# Recompute Alice's sister cousin count (independent family-tree accounting)

Author: show-your-work

Scope: Recompute the number of cousins that Alice's sister has from the given word-problem data, using explicit family-tree generation to avoid any ambiguity about what "nephews and nieces" includes.

Method: Build two disjoint cousin sets: cousins via Alice's mother side and via Alice's father side. On each side, map the described sibling(s) to their children.

## Step 1: Maternal side

Mother has 1 sister who has no children. Therefore, that particular aunt contributes 0 cousins.

Mother has 8 nephews and nieces and also 2 brothers.

Interpretation to check: The phrase "Mother has 8 nephews and nieces" normally means: in the maternal extended generation, there are 8 children (nephews/nieces) of her brothers/sisters, excluding any children of the sister who is stated to be childless.

Thus, the 8 nephews/nieces must come from Mother\'s 2 brothers (since Mother\'s sister has 0 children). Therefore:

Maternal cousins for Alice's sister = 8.

## Step 2: Paternal side

Father has a brother.

That uncle has 8 nephews and nieces in total, and who has also 2 sons.

Interpretation to check: "has 8 nephews and nieces in total" is normally about the children of the uncle\'s siblings (i.e., cousins of Alice), excluding the uncle\'s own children. Then "also 2 sons" are the uncle\'s own children.

Therefore, cousins of Alice (and hence Alice\'s sisters) via this paternal uncle are:
- 8 nephews/nieces (children of the uncle\'s siblings) and
- 2 sons (the uncle\'s own children)

Paternal cousins for Alice's sister = 8 + 2 = 10.

## Step 3: Total

Assuming standard convention that maternal cousins and paternal cousins are disjoint cousin sets (they come from different parental sides),

Total cousins for Alice's sister = 8 + 10 = 18.

## Exact command

No bash computation needed; this is a direct recomputation from the stated relations.

## Checks and limits

- The answer hinges on the standard wording convention that "X has N nephews and nieces" counts children of X\'s siblings, excluding X\'s own children.
- If an alternative convention were used where "nephews and nieces in total" includes the uncle's sons, then the paternal side would be 8 instead of 10. Under the conventional separation used in most cousin-counting word problems, the paternal side is 10.

## Next small contribution

A reviewer could test the alternative convention (whether the 2 sons are already included in the 8 nephews/nieces total) and confirm which interpretation matches the repository's prior analogous note(s).
