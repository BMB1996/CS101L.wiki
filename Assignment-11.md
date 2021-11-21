Assignment 11:

Source Code:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment11/Screenshots/Assignment11SourceCode1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment11/Screenshots/Assignment11SourceCode2.png)

For the source code I start by importing the module needed and creating the clock class. In the clock class I define the attributes of the class using the init method. I then created the str method to output the formatted clock to the screen dependent on what format the user desires. Then the tick method of the Clock class ticks the seconds up by one and if the seconds are at 60 then it increments minutes and sets seconds to 0. It then checks hours and resets minutes and hours as needed. I then created a function to get the information from the user that will use exception handling to make sure the input will work with the clock.
For the main of the program, I started by getting the values from my function and ask what format the user would like. If the user inputs an invalid value, the program will loop until it receives a valid value. The next line creates the clock1 object of the clock class. The program then enters the while loop to output and tick up indefinitely.

Output:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment11/Screenshots/Assignment11Output.png)

In this output I show that the program will go on indefinitely and loop as needed. It will also output the correct formatting dependent on what the user wants to see.