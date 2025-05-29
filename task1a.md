# Please write your answers for Task 1A here ...
## TASK 1A: Bash Basics
### Activity 1
Once installed, open the terminal, run the whoami command? Type the output below.  
$ whoami  
neogi

### Activity 2
Run pwd to find where you are currently! Type the output below.  
$ pwd  
/c/Users/neogi

### Activity 3
Create a new directory named task1 and download the file (the file is intentionally large! please find ways to deal with it 🙂) using the terminal inside the folder. It should be saved as myfirsttask.xlsx. Type your code below.  
$ mkdir task1  
$ cd task1  
$ curl -L -o myfirsttask.xlsx "https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/export?format=xlsx"  

### Activity 4
Good work! Now, check the contents of the Excel file using xlsx2csv. Let’s try some data wrangling using shell commands now. We want you to remove the srl column from the 1st subsheet named Scores-1 and save the data in cleaned.csv (in the same directory where you are working). Type your code below.  
$ xlsx2csv -n "Scores-1" myfirsttask.xlsx temp.csv  
$ cut -d',' -f2- temp.csv > cleaned.csv  
$ rm temp.csv  

### Activity 5
How many centres can you find in Tamil Nadu? Type your answer and the code below. (Hint: Count occurrences using grep)  
$ grep -i "Tamil Nadu" cleaned.csv | wc -l  
