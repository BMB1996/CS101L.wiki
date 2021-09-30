SourceCode
Image 1
![](https://github.com/BMB1996/CS101L/blob/main/Assignment4/Screenshots/Source1.png)
Image 2
![](https://github.com/BMB1996/CS101L/blob/main/Assignment4/Screenshots/Source2.png)
Image 3
![](https://github.com/BMB1996/CS101L/blob/main/Assignment4/Screenshots/Source3.png)
Image 4
![](https://github.com/BMB1996/CS101L/blob/main/Assignment4/Screenshots/Source4.png)

In the source code I first finished defining the functions in the code such as get_bank(), or get_wager(). Then in the main program we start a while loop that iterates until a playing is False. in this while loop we call the get_bank so that we can get an input from the player to enter their total amount of chips. I then start a list for the records of the bank after every round, as well as start a counter for the number of rounds. In a new while loop we iterate until the player has no money left. In this loop we get the wager by calling its function and "spit the reels". We then compare the numbers given to find matches and determine the payout and add that to the players bank. Then we print in essence an info panel that shows the player important information. When this loop finishes iterating we show how many rounds it took for the player to lose all of their money and their "high score", and ask them if they want to play again.

Output
Image 1
![](https://github.com/BMB1996/CS101L/blob/main/Assignment4/Screenshots/Assignment4Output.png)

In this output, at the top we see they message of if the player wants to play again from a previous set. When the y is input the program runs again. The player puts in 5 as the starting bank and 5 as the wager. The player matches 2 and wins 15, then bets it all again and loses everything which prompts the player if they want to play again. This time the answer is n so the program stops running.