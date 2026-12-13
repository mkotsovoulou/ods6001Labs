# Python Lab 1.2: Using Build-in Functions

To start this lab practice, open your course Codespace (see *Set Up Your Programming Environment* in Blackboard) and type in the Terminal:
```
cd /workspaces/ods6001Labs/labs/lab1_2
code lab1_2.py
```

Create a program to:
1. ask the user to type their name and store it in a variable
2. display the length of the name
3. convert the name in upper case letters, without printing it.
4. display the lowest character in alphabetical order in the name

<details>
<summary>
Hint 1:
</summary>

```
- the built-in function to count the characters in a string is: `len()`
- the built-in function to find the smallest/lowest character in alphabetical order is `min()`
```

</details>

Keep in mind that the sample solution is not the only solution. There are different ways to reach to the same result...

And here is the Solution...

<details>
<summary>
Sample Solution:
</summary>

```
name = input("What is your name?")
print(len(name))
name = name.upper()
print(min(name))
```

</details>

### Execute your program

Remember in order to execute your code, you type in the terminal:

```
python lab1_2.py
```

Make sure that the output is correct. For `John` it should display `4`, and the lowest letter is `H` (in uppercase)


## Submit your code

When you are happy with your solution:

1. In the Explorer on the left, right-click `lab1_2.py` and choose **Download**.
2. In Blackboard, open the matching item, drag the file into the submission area and click **Submit**.

![Image of download](download.png)

# Done!
:tada:
