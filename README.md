# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="328" height="31" alt="image" src="https://github.com/user-attachments/assets/0c036327-b0a5-4b2a-bd87-14f0a3b0f734" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="323" height="43" alt="image" src="https://github.com/user-attachments/assets/d2df4aee-3fc3-4188-8a66-de8dc5a2eaef" />


Create the file Rose.txt

## COMMAND AND OUTPUT

<img width="564" height="403" alt="image" src="https://github.com/user-attachments/assets/2e731ed6-ba45-423c-bac0-20ff2a3fdee6" />

Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="486" height="92" alt="image" src="https://github.com/user-attachments/assets/7664ca1a-5fbf-49af-b811-24db7977611c" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="493" height="91" alt="image" src="https://github.com/user-attachments/assets/5684219a-0fda-4d1e-b6ad-150ed9dec4fe" />

Remove the file hello1.txt


## COMMAND AND OUTPUT

<img width="336" height="42" alt="image" src="https://github.com/user-attachments/assets/0f67b09d-b2b5-4424-b61b-5490792f1da8" />

List out all the associated file extensions 

## COMMAND AND OUTPUT


<img width="469" height="618" alt="image" src="https://github.com/user-attachments/assets/c82d349d-d233-4c07-8166-e41a42317d18" />

Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="511" height="186" alt="image" src="https://github.com/user-attachments/assets/800aa17c-d9ee-4ec2-ab66-0ef01b179e85" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT



<img width="385" height="72" alt="image" src="https://github.com/user-attachments/assets/a6e80eb4-58ab-4751-9589-901400619596" />

Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT



<img width="570" height="294" alt="image" src="https://github.com/user-attachments/assets/538f7e37-2e33-4c02-8ac7-8ae96f4aad54" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT


<img width="385" height="167" alt="image" src="https://github.com/user-attachments/assets/2e8b68b7-44c1-456f-a6cb-5792ba0977f5" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT


<img width="457" height="130" alt="image" src="https://github.com/user-attachments/assets/39f38093-7882-4a56-9fe6-098c00a3357f" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT


<img width="412" height="432" alt="image" src="https://github.com/user-attachments/assets/03dfca48-c061-4bf3-9cf4-e4821e5022d9" />


# RESULT:
The commands/batch files are executed successfully.
