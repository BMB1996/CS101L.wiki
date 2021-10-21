Source Code:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/SourceCode%231.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/SourceCode%232.png)

First, I defined the functions open_file and get_min_mpg. open_file can I use the default mode to open the file in read mode and used passed the argument 'w' to mode to write to a file. The file will handle FileNotFoundErrors and IOErrors by outputting a message to the user and trying again to get the file name. The get_min_mpg function asks the user for a number and can handle exceptions that are out of range and can't be converted to floats. Then in the program I start by getting min mpg and opening the file to read from. I then create a list of the lines to compare the combined fuel economy. in the for loop it checks all lists in the list at location 7 which is the combined fuel economy and if it is greater than the min mpg. It then adds those to a list and a new for loop iterates through that list and outputs the things in the list to a file designated by the user.

Output in file:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/InProgramOutput.png)

This output shows that the program will let the user know if an item is unavailable to be converted and will repeatedly ask for valid inputs.

Output Vehicles:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/OutputVehicles%231.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/OutputVehicles%232.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/OutputVehicles%233.png)

In these screenshots the program outputs to a file all the vehicles with combined mpg of 99  miles per gallon or more from the vehicles.txt file.

Output Vehicles2:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment7/Screenshots/OutputVehicles2.png)

This screenshot shows the output of combined fuel economy of vehicles in vehicles2.txt that are over 15.