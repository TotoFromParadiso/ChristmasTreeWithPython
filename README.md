GitHub README
Christmas Tree Python Project 🎄

A simple Python mini project that prints a Christmas tree in the console using loops and pattern printing.

Project Overview

This project creates:

A leafy Christmas tree made with * symbols
A tree trunk made with | symbols
Proper spacing to keep the tree centered

It is a great beginner project for learning:

for loops
String multiplication
Spacing and alignment
Pattern printing in Python
Example Output
         *
        ***
       *****
      *******
     *********
    ***********
   *************
  ***************
 *****************
*******************
        |||
        |||
        |||
Technologies Used
Python 3
How to Run
Install Python on your computer
Copy the code into a Python file, for example:
christmas_tree.py
Run the program:
python christmas_tree.py
Code
# Adjust the height of the tree
height = 10

# Build the leafy part of the tree
for i in range(height):
    spaces = ' ' * (height - i - 1)
    stars = '*' * (2 * i + 1)
    print(spaces + stars)

# Build the trunk of the tree
trunk_width = 3
trunk_height = 3
trunk_spaces = ' ' * (height - trunk_width // 2 - 1)

for i in range(trunk_height):
    print(trunk_spaces + '|' * trunk_width)
