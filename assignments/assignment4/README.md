# Programming Problem 4: File Manipulation and String Functions

> The purpose of this assignment is to test your understanding and application of the concepts discussed up to **Week 3**:
>
> - read data from files
> - parse and extract information from strings

## Specifications

Create a program which will read a text file containing some text and determine if the text inside a file contains a single character, a single word, multiple words, a sentence, a paragraph or a full document.

- if the document is empty contains no characters, return empty.
- if the document contains a single character, return character.
- if the document contains a single word (no spaces and periods) return word.
- if the document contains multiple words (more than one space) and a period return sentence.
- if the document contains multiple sentences (more than one period) its a paragraph.
- Every paragraphs ends with a new line character ("\n") if the text contains more than one new line character is a document.

- ask the user to provide the filename
- display 'File not found' if the user types an invalid filename

Remember to strip all spaces before and after your string before proceeding.
You can replace all instances of two spaces with one space.

To start this assignment, open your course Codespace (see *Set Up Your Programming Environment* in Blackboard) and type in the Terminal:
```
cd /workspaces/ods6001Labs/assignments/assignment4
code assignment4.py
```

### Hint 1 :
use a loop to keep replacing as long as 2 consequtive spaces exist in the string.

### Hint 2 :
use the str.count(" ") is find out how many spaces exist.
and string.count(".") to count how many periods.


The order by which you will test the conditions in your if statements plays an important role.

Test your program with different files provided in your folder.


## Some Technical Details: A Basic Python main()

In some Python scripts, you may see a function definition and a conditional statement that looks like the example below:
```
def main():
    print("Hello World!")

if __name__ == "__main__":
    main()
```
In this code, there is a function called main() that prints the phrase Hello World! when the Python interpreter executes it. There is also a conditional (or if) statement that checks the value of __name__ and compares it to the string "__main__". When the if statement evaluates to True, the Python interpreter executes main().

In this program write your code to accept user input in def main():


## Execute and Test your program

*Remember*: in order to execute your code you type in the terminal:

```
python assignment4.py
```

sample1.txt should return empty

sample2.txt should return character

sample3.txt should return words

sample4.txt should return sentence

sample5.txt should return paragraph

sample6.txt should return document



## Submit your code

When you are happy with your solution:

1. In the Explorer on the left, right-click `assignment4.py` and choose **Download**.
2. In Blackboard, open the matching item, drag the file into the submission area and click **Submit**.

![Image of download](download.png)

# Done!
:tada:
