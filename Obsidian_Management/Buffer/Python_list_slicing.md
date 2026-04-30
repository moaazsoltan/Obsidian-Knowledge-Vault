---
tags:
  - python
  - arrays
  - realisations
aliases: d96f7e78-edd6-482a-a566-3b5186815914
created: 2025-07-09 09:15:21
modified: 2025-07-09 09:15:21
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`
# Even Teams

Fantasy Quest PvP teams are _uneven_ when the match begins. We need a function that will correctly split the two teams evenly.

## Assignment

**Complete the `split_players_into_teams` function**.

It accepts a list of players (strings representing their names) and returns two lists _in this order_:

1. A new list of all the players with even-numbered indexes in the original list.
2. A new list of all the players with odd-numbered indexes in the original list.

Use a [slice](https://www.learnbyexample.org/python-list-slicing/) with a "step" to create two new lists from the `players` list. Don't be afraid to consult your spellbook for list slicing help!


```python
def split_players_into_teams(players):
    even_numbered = players[0:len(players):2]
    odd_numbered = players[1:len(players):2]
    # for i, player in enumerate(players,0):
    #    if i%2 == 0:
    #        even_numbered.append(player)
    #    else:
    #        odd_numbered.append(player)
    return even_numbered, odd_numbered
```