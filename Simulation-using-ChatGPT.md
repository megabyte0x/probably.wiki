# Flow Stimulation

## Parameters
- Total prize money: $100
- Number of players: 100
- Ticket price: $10
- Initial pool amount: $15000
- APY: 1.04%

## Cap Calculation
The cap value for this game is 0.4, which means that no player can have a probability of winning greater than 40%.

```
Gini coefficient = 0.3
HHI = 1700
Number of players = 100
Industry standard cap = 0.4
Cap = min((0.3 + 1700) / (0.3 + 1700 + 100), 0.4) = min(18, 0.4) = 0.4
```


## Game Simulation
- 100 players buy a ticket with a unique random number and invest different amounts of money, let's say the total investment in the game is $5000.
- Number of tickets sold is 100.


```
Probability of winning for player i = min((Investment of player i + (1/Number of Tickets Sold)) / (Total Investment + (1/Number of Tickets Sold)), Cap)
```


## Returns
At the end of one single game round, the returns generated will be:
- returns from liquidity pool = Final pool amount * APY = $15000 + $1000 (from ticket sales) * 1.04% = $1542.4

It's important to note that this is a simplified example and in a real-world scenario, you would need to take into account other factors such as legal regulations and player feedback. Additionally, it's important to monitor the game's financial performance regularly and adjust the parameters as necessary to ensure fairness and profitability.

----

# Conditioned Simulation

- Total 2 tickets are sold for a round. 
- Ticket prize: $10
- Player A buys a ticket and invest $100
- Player B buys a ticket and invest $0

- On Sunday, the players enter a round with the above mentioned tickets. 
- During the round, the players' investments are locked for 24 hours.
- On Monday, a random number is generated and Player B wins the prize with a random number equal to their ticket number.
- Player B's ticket is terminated and the prize money of $100 is transferred to their account.
- Player A's ticket is still active and they have the option to use it in future rounds with the existing investment of $100 or purchase a new ticket and invest in it.

