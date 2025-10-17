In progress

Optimal selection of spells for Noita. Currently, problem is abstracted s.t.

- Spells are only damaging
- They modify cast time by a constant

Problem is to find the optimal selection of up to N spells to maximize DPS. Also accounts for recharge time.

Original solution was to try and bound search by pruning spells which were dominated by other spells (i.e. damage greater and cast time less). Then learnt about fractional programming, so solution became much faster :)
