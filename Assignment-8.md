Assignment 8:

Source Code:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Source1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Source2.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Source3.png)

In the source code I first import the math module as I know i will have to take the square root for the standard deviation. I then start to define the functions that I would like to call in the program. I like to make a menu function so that there aren't large blocks of repeating print statements in the main block. I then chose to make a function for adding a grade and it will path to which list it will have to add the grade to. I do this because the options to add to either list are very similar. I do the same for the remove function for the same reasoning. Also in these functions I add a try statement to stop an error from occuring if someone types something like ninty-nine. The next function is the mean function and I started off not having this function, but it shows up in the display panel as well as needing a mean in the standard deviation function so I found it easier to have a function to call that retrieves the value. The last function was the standard deviation and I made this a function because it is a lot of calculation that makes the program hard to read and I would need this in 2 places and it would distract from the main program and make it less readable.
On to the main block of code, I first initialize the empty lists for tests and assignments, and the variable for start to True. I could have just done while True and had the statement for q break, but I chose to do it this way. I then create the while statement to loop through for the user to input their information. I start with the menu call and get the input. Then the program checks their menu option with the if statements and when it finds one the program calls the appropriate function or the method is executed.

Output:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8output1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Output2.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Output3.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment8/Screenshots/Assignment8Output4.png)

In the first image we see the menu first and I input option one and the score of 95 and then display the information. I then demonstrate that the remove option works as well as displays a message that the grade cant be found if it isn't in the list. I then input some grades to get a list of values to display that they will be put into the lists and display correctly. I then show that q will exit the program. q can be uppercase or lowercase same with d