# 28 December 2026 | Handling zero prices in a JavaScript calculator

*Automated summary of public project work*

The [Asia Trade Intelligence browser demo](https://dharam029.github.io/Trade-Intelligence/) added a landed-cost calculator with English and Chinese feedback. It checks that quantity is a safe whole number and that calculated costs are finite before displaying them.

A zero sale price makes the margin percentage undefined because the formula divides by that price. The calculator keeps valid total and unit costs visible, shows a dash for margin and explains why. This separates a missing result from a genuine 0% margin.

**Try it:** Set the sale price to zero, then change it to the unit cost of a positive-cost item. Only the second case should show a zero margin.

[Public commit and implementation](https://github.com/Dharam029/Dharam029.github.io/commit/66fcb51093d44029bfcd3440758d1f59b8982b30)