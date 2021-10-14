Source Code
![](https://github.com/BMB1996/CS101L/blob/main/Assignment6/Screenshots/Lab06SourceCode1.png)
![](https://github.com/BMB1996/CS101L/blob/main/Assignment6/Screenshots/Lab06SourceCode2.png)

At the beginning of the program I define the functions menu(), encrypt(), decrypt(), and get_user_info(). For menu() I made a print statement and I made this a function because I didn't want to jumble the screen with large amounts of print text. In the encrypt() function i set 2 parameters; one the text to encrypt and the second for the shift. I did the same for the decrypt() function and these two functions are very similar. For both I iterate through the text and look if every character is a character in the alphabet. If they are they check to see if the character would go out of the bounds of the alphabetical characters, and if they do, it subtracts 26 for encrypt and adds 26 for decrypt. If the characters land on a point that has a alphabetical character they that is added to the new word. If the character is not abphabetical to begin with it stays the same. For get_user_info() I again didn't want clutter in the main program so I used this function in the program.

Output:
![](https://github.com/BMB1996/CS101L/blob/main/Assignment6/Screenshots/Lab06Output.png)

In the output, I typed 1 and wanted to encrypt 'hello world' and it returned the encrypted message. I then input that encrypted message with the same shift for decrypt and it returned 'HELLO WORLD'. I then show that if the user inputs an invalid menu option the program will prompt the user to enter a valid option and continue with the loop. When the user quits the program wishes them an extraordinary day.