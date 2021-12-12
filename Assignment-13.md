Source Code:

Functions:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment13/Screenshots/Functions.png)

In this program we have the function that will be tested.

TestCode:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment13/Screenshots/TestCodeOne.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment13/Screenshots/TestCodeTwo.png)

In the Test program I start with importing unittest, Grades file, and math. I then create the class to perform the unit test functions. The first method tests the total function and makes sure the total is correct if the list has elements in it. The second will test to see if it returns 0 if the list is empty. The third tests to return the average of a list that is limited to 5 places after the decimal, same with the fourth one. The fifth test checks to see if the list is empty and if it is it returns math.nan. The sixth one tests the median for an odd length and the seventh one is for the median of a list of even lengths. The last test returns -1 because of a raised value error in the function for a list in the median function that is passed an empty list.

Output:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment13/Screenshots/Output.png)

As you can see, Everything is OK