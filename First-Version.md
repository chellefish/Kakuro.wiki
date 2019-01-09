I started working on the UI first by following the [Stanford tutorials on Swift](https://www.youtube.com/watch?v=TZL5AmwuwlA&index=2&list=PL3d_SFOiG7_8ofjyKzX6Nl1wZehbdiZC_&t=0s). 


![](https://github.com/chellefish/Kakuro/blob/7580ddd23a005b1a2a50584b09f8267239554878/Screen%20Shot%202019-01-08%20at%2011.15.47%20PM.png)


Here is how I planned the logic of the game:


I will be making a 3x3 Kakuro, so that means that the user will be able to fill out four boxes (the outer five boxes will be reserved to mark the sums which the rows and columns must add up to). 
I plan on only giving the user numbers from 1-5, so the maximum sum will be 6. There are 2^6 (or 64) combinations of sums. 


I will set up the board as a 3x3 array and use a function that generates random numbers (limited up to 6) and fill elements in the first row and column (except for element [0][0]) separately to ensure that the board is solvable. For example, if I fill in [0][1] with 4, I will generate random numbers for [1] column, though this time under two conditions that (1)the random numbers must be less than 4 and (2)add up to 4 altogether. I would set (1) as the conditions for both elements in the column, but (2) only for the second element. 
