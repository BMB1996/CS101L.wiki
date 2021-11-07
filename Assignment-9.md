Assignment 9:

Source Code:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment9/Screenshots/SourceCode1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment9/Screenshots/SourceCode2.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment9/Screenshots/SourceCode3.png)

In the source code I initialize the functions needed for the program. The first one I made was read_in_file where I open the file and read the information into a list. In this function I wanted to use the with statement so that I could cut down on a line to close the file. I also make sure the file can be found and if not it asks for a valid file. I then define the number to month function so that I can output the name of the month rather than the month. Then the create reported date dict function creates a dictionary that holds what dates offences take place. The create reported month dict function creates a dictionary to count how many crimes were reported in each month. This function starts by checking if the month is in the dictionary and if it isn't it creates a spot for it with a value of 1. If the month is in the dictionary then the program adds one to the value for each instance. The same goes for the create offence dict function. The create offence by zip function starts similarly, but differs when it gets to the value that it enters if there is no key that is the same as the check. In this case it creates a dictionary of its own where the program begins to add items to the dictionary at that value. These values are the zip codes and a counter of how many of the offence were committed in that zip.
I then start the body of the file by using the if statement to initialize the rest of the program if the program is run from that file. I then get a file name from the user and pass it to the read in file function. I then call the reported month dict function and give the returned value a variable and use that to compare the values to find the month with the highest amount of offences committed. I then do the same with the the highest type of offence. I then get an offence that the user would like to look for and output a table of zip codes and the respective amount of times that offence has been reported in that zip code.

Output:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment9/Screenshots/Assignment9Output.png)

In the output I showcase that the program will continue to ask the user for a file until a valid file is found. The program then outputs a formatted print statement showing what month has the most amount of crimes and just how many were committed in that month. Similarly it outputs a formatted output of the number of the crime that is committed most. It then asks for an offence until it gets a valid input and prints a formatted table of the zip code and the amount of crimes that were reported in that zip for that crime.