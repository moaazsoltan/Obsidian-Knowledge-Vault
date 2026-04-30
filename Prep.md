---
tags:
aliases:
created: 2026-04-22 15:25:46
modified: 2026-04-22 17:23:22
visit-later: true
parent:
uid:
---
## Odoo Proc steps

1. What is the difference between a logical query plan and a physical query plan?
2. Why is SQL called declarative in the context of query optimization?
3. Which rewrite rule turns a Cartesian product followed by a selection into a join, and why is that so important?
4. What is predicate pushdown, and why does it help?
5. What is projection pushdown, and what important “gotcha” must be remembered before pushing projections down?
6. Why can two logically equivalent join orders have very different execution costs?
7. Why do many systems restrict optimization to left-deep trees?
8. What is an interesting sort order, and why might an optimizer keep a plan that is not currently the cheapest?
9. Why does cost estimation depend on cardinality estimation?
10. What does `NDV` mean, and how is it used in estimating selections or joins?
11. Why can an unclustered index be worse than a full scan when many tuples match?
12. In a foreign-key join, why can the result size sometimes be known exactly?
13. Why is correlated evaluation of nested subqueries often inefficient?
14. What is the difference between a join and a semijoin?
15. What kind of query pattern is anti-semijoin meant to capture?
16. What is a materialized view, and why is incremental maintenance usually better than full recomputation?
17. Why are `MIN` and `MAX` harder to maintain on deletions than `COUNT` or `SUM`?
18. What is the Halloween problem in update optimization?