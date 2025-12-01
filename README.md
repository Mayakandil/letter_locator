# Letter locator 📝

This is a simple Python project that asks the user to enter a statement and a letter,  
then finds all positions (indexes) where that letter appears in the given statement.

---

## 🔧 Requirements

- Python 3.x

No external libraries are needed.

---

## 🚀 How to Run

1. Make sure you have Python installed.
2. Save the script in a file, for example:


   ```bash
   letter_finder.py
3. Open a terminal or command prompt in the same folder
4. Run --> python letter_finder.py
5. Follow the prompts:
Enter a statement (sentence).
Enter a letter to search for.


# Example 🧪
-> input 
Enter a statment: hello world
Enter a letter: l

-> output
the letter l is found in the given statment at [2, 3, 9]



# Code Overview 📂
statment → list of characters from the input string
letter → the character to search for
at → list that stores all positions where the letter is found
for loop → goes through each character and checks if it matches letter
print → displays all positions


# 🔮 Possible Improvements
Ignore case (treat A and a as the same).
Handle the case when the letter is not found.
Allow searching for a word instead of a single letter.
