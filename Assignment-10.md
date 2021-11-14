Assignment 10:

Source Code:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment10/Screenshots/Assignment10Source1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment10/Screenshots/Assignment10Source2.png)

I began by initializing the functions that I created such as the open_file function. In this function I loop through a try statement to get a file from the user and return the total document as one string. I then create the clean_text function that goes through the returned string and splits the text by spaces, then strips it of periods and commas. In this function it replaces the word at that index with the cleaned word and returns the list. Next I created the word count function that goes through each word in the new list and creates a dictionary of those words and counts how many times they occur, but only if the length of the word was greater than 3. The last function I created was to get the top ten words used. for this I created a for loop that loops through ten times. Then the next loop checks to see if the word has been used and if it has then it will continue. If it hasn't it will check to see if the value is greater than the current value and replace it if the value is higher. 
for the main section of the program i call these functions to get the file, the list of words, then clean and count them. It then starts to print the table formatted and the information gotten from the functions before. I then found it easier to use a for loop in the body of the program to find the number of words that are used only once and print that to the screen as well as using the len method to get the number of unique words in the text.

Output:

![](https://github.com/BMB1996/CS101L/blob/main/Assignment10/Screenshots/Assignment10Output.png)

For the output I first show that the program will continue to ask the user for a file until a valid file is given. The program then prints out to the screen a formatted table of the most used words from most to least from one to ten, using number of frequency, then word, then the count. After the table is printed, the program prints the number of words that are used only once and then the number of unique words, all of these are words that are of length 4 or greater.