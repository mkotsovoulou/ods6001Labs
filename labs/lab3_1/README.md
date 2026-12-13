# Python Lab 3.1: String manipulation - Functions - Loops

> The purpose of this practice is to help you apply the concepts discussed up to **week 3**:
>
> - obtain user input
> - define functions that accept parameters and return values
> - call functions
> - perform string manipulation / iteration
> - use conditional expressions

To start this lab practice, open your course Codespace (see *Set Up Your Programming Environment* in Blackboard) and type in the Terminal:
```
cd /workspaces/ods6001Labs/labs/lab3_1
code lab3_1.py
```

In `lab3_1.py` in the editor, write a program which will:

1. Define the avg_digits() function:
    - The function should accept one string parameter, and return the `average` of the digits in the string.
    - sum and countdigits are initialized to 0
    - The main part of the function should repeat the steps for each character in the string:
        - if the character is a digit:
            - add the number to the sum
            - increment the countdigits variable to keep track of how many digits exist

2. The main program should:
    - Read a sentence or a string from the user
    - Call the avg_digits() function by passing `str1` as an argument. Assign the value returned from the function to an `average` variable.
    - Display the `average` using only 2 decimal points.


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

You can use a for loop

<details>
<summary>
Hint 1 : Iterate through every character in a string
</summary>


```
for char in input_str:
    ....
    ....
```

</details>


Use char.isdigit() function. This function return true of the character is a digit and false other wise...

<details>
<summary>
Hint 2 : Check if the character is a digit
</summary>

```
def avg_digits(input_str):
    sum = 0
    countdigits=0
    # repeat the steps below for each character in the string
    for char in input_str:
        # is the character a digit?
        if char.isdigit():
             # increment the countdigits
             # add the number to the sum

    #return the average (sum/countdigita)
```
</details>

Use print(f" ") to format your output

<details>
<summary>
Hint 3 : how to print only two decimals
</summary>

```
 print(f"{average:.2f}")

```

</details>


## Execute your program

Remember in order to execute your code you type in the terminal:
```
python lab3_1.py
```

Check that your code produces correct results.

For the sample string provided, the average is:  6.333333333333333 and when formatted using 2 decimals, the correct output should be 6.33



## Submit your code

When you are happy with your solution:

1. In the Explorer on the left, right-click `lab3_1.py` and choose **Download**.
2. In Blackboard, open the matching item, drag the file into the submission area and click **Submit**.

![Image of download](download.png)

# Done!
:tada:
