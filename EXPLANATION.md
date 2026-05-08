# Token.sol Implementation Notes

Here is a short explanation of what I added to the contract and why, in order to pass the tests.

### 1. Array for Holders (Swap and Pop)
I created an array called `holders` to keep track of the users who should receive dividends. 
To save gas, we need to remove users when their balance drops to 0. Instead of shifting array elements (which costs a lot of gas), I used the "swap and pop" method in `_removeHolder`. I swap the element we want to delete with the last element of the array, and then I use `.pop()`.

### 2. Dividend Math
Inside `recordDividend()`, I calculate the user's share. 
I used `msg.value.mul(balanceOf[h]).div(supply)`. It is important to multiply first and then divide. Since Solidity does not have decimals, dividing first can result in 0. I also used SafeMath because the contract uses Solidity 0.7.0.

### 3. Allowances
I added a nested mapping for the allowances: `mapping (address => mapping (address => uint256)) public allowances;`
I used a nested mapping because a single token owner needs to be able to approve multiple different spenders for different amounts at the same time.