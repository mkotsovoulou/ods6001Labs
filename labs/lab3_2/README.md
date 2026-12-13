# Python Lab 3.2: Reading and Extracting Information from Files

> The purpose of this practice is to help you apply the concepts discussed up to **now**:
>
> - open a file
> - read the contents of the file
> - search inside strings for data
> - parse data

To start this lab practice, open your course Codespace (see *Set Up Your Programming Environment* in Blackboard) and type in the Terminal:
```
cd /workspaces/ods6001Labs/labs/lab3_2
code lab3_2.py
```

In `lab3_2.py` in the editor, write a program which will:
Search in a file named `datafile.txt` for all values in the `xmax` attribute, add them and display the sum.
Open the datafile to observe the structure of the data...

The basic algorithm of the steps you have to perform is as follows:

1. Open the "datafile.txt"(included in your workspace)
2. Read the file contents for the file into a string variable
3. Split the file into 'lines' for processing
4. Loop through each line to search for `xmax`
    -   if the line contains `xmax`
        - extract the number
        - add the number to the sum
5. Print the sum



To open the file and read the contents into a string variable use the open(filename) function.
Remember that the open function returns a file handler...
which you use to read()

<details>
<summary>
Hint 1 : Open and Read
</summary>


```
fileh = open("datafile.txt")
data = fileh.read()

```
Of course you can also use readlines() instead of read() which will read and split at the same time...
but in this example, we will split the string in the next step...

</details>

use the method splitlines() on the data and assign it to a lines collection

<details>
<summary>
Hint 2 : Split data into lines
</summary>


```
lines = data.splitlines()
```

</details>

The next step is to write a loop to find the lines with `xmax` and print them

<details>
<summary>
Hint 3 : Loop, Search and print
</summary>

```
 for line in lines:
    if "xmax" in line:
        print(line)

```
At this point you can run your code and see the output...


</details>

Your output should look like the following:
```
        "xmax": 451,
        "xmax": 732,
        "xmax": 984,
        "xmax": 399,
        ...
```

Now you need to think of a way to slice this string from the position after the colon : and before the comma ,
Think how you can find the position of the colon, and store it in a variable.
then think how you can find the position of the comma, and store it in a variable.
Finally use the slice [ ] method to extract the number, but strip also the white spaces.
Before adding the extracted number to the sum, convert it to an integer.

<details>
<summary>
Solution
</summary>

```
fileh = open("datafile.txt")
data = fileh.read()
print(type(data))
lines = data.splitlines()
sum=0
for line in lines:
    if "xmax" in line:
        colon = line.find(':')
        comma = line.find(',')
        number = int(line[colon+1:comma].strip())
        sum += number
print(sum)

```
</details>


## Execute your program

Remember in order to execute your code you type in the terminal:

```
python lab3_2.py
```

Check that your code produces correct results.

For the sample datafile provides the sum of all xmax should be 13487.



## Submit your code

When you are happy with your solution:

1. In the Explorer on the left, right-click `lab3_2.py` and choose **Download**.
2. In Blackboard, open the matching item, drag the file into the submission area and click **Submit**.

![Image of download](download.png)

# Done!
:tada:
