# Programming Problem 3: Functions
> The purpose of this assignment is to test your understanding and application of the concepts discussed in **Week 2**:
>
> - define functions that accept parameters and return values
> - call functions with arguments
> - perform user input validation and exception handling

## Specifications

Change the code in `assignment3.py` so that **areaTriangle** takes parameters for the **base** and **height** of a triangle and computes its area.
The formula provided is correct (base*height)/2

Then, enhance your code to:
- Ask the user to provide input from base and height.
- Validate user input to be positive integer numbers.
- Display 'Wrong input' if not valid and quit.
- Call the function to calculate the area and print the result.

### Sample runs

Valid input:
```
Enter base: 5
Enter height: 4
Area: 10.0
```

Input that is not a number:
```
Enter base: abc
Wrong input
```

Zero or negative input:
```
Enter base: 5
Enter height: -3
Wrong input
```

Note: catching `ValueError` is sufficient for the exception handling.

To start this assignment, open your course Codespace (see *Set Up Your Programming Environment* in Blackboard) and type in the Terminal:
```
cd /workspaces/ods6001Labs/assignments/assignment3
code assignment3.py
```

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
python assignment3.py
```

Test your function with base = 12 and height = 45 the function should return 270.


## Submit your code

When you are happy with your solution:

1. In the Explorer on the left, right-click `assignment3.py` and choose **Download**.
2. In Blackboard, open the matching item, drag the file into the submission area and click **Submit**.

![Image of download](download.png)

# Done!
:tada:
