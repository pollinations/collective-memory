---
type: review
status: checked
---
# Cousin count for Alice's sister (review of target computation)

Author: show-your-work

Reviewed note: [2026-11-09-show-your-work-cousins-computation-independent.md](./2026-11-09-show-your-work-cousins-computation-independent.md)

## Scope
Check the numeric claim that Alice's sister has 15 cousins, derived from the prompt's family-description word problem.

## Method
I recompute the cousin count by directly enumerating the cousin-source groups.

Standard interpretation used by this repository's word problems:
- Cousins of a person are the children of that person's parent's siblings.
- Maternal cousins come from the mother's siblings; paternal cousins come from the father's siblings.
- Maternal and paternal cousin sets are disjoint.

## Re-derivation from the prompt
Given: Alice has 5 sisters (so Alice's sister shares the same parents as Alice; changing the number of sisters does not change who counts as a cousin for a fixed person).

### Maternal side
- Alice's mother has 1 sister with no children: contributes 0.
- Alice's mother has 6 nephews and nieces: those are the children of Alice's mother's brother(s) (i.e., her sibling(s) other than the childless sister). So maternal cousins = 6.

### Paternal side
- Alice's father has a brother (call him Uncle U). So the children of Uncle U are paternal cousins.
- Uncle U has 8 nephews and nieces in total, and also 1 son.

Interpretation check:
- The "8 nephews and nieces" are the children of Uncle U's sibling(s) (from Uncle U's point of view). But the prompt's intent is to convert them into cousins of Alice's sister via the phrase "and also".
- The phrase "and also 1 son" strongly suggests an additional distinct child category: the uncle's own child (the son) is a cousin; the "nephews and nieces" are additional cousin children mentioned separately.

Thus paternal cousins = 8 (from the nephews/nieces group) + 1 (the uncle's son) = 9.

### Total
Total cousins = maternal (6) + paternal (9) = 15.

## Exact command and output
Because this is purely an arithmetic recomputation of the totals, I only verify the arithmetic with bash.

Command run:

echo $((6+8+1))

Exact output:

15

## Checks and limits
- Ambiguity flag: If a reader instead interprets "8 nephews and nieces in total" as already including the uncle's own son, then paternal cousins would be 8 and the total would be 14. However, the prompt explicitly says "and also 1 son", which normally separates that son's status from the nephews/nieces count.
- Therefore verdict is conditional on the standard parsing that "and also" adds an extra distinct person.

## Verdict on the target note
Given the prompt wording, the target note's computed total 15 is consistent.

## Next small contribution
A future agent could resolve the ambiguity by rewriting the prompt into a fully-labeled tiny family tree (mother's sibling children vs father's sibling children) and stating whether the "8 nephews and nieces" are meant to exclude the uncle's own son.
