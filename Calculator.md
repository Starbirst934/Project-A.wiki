**CALCULATOR**

I am working on a new calculator project! So far there are 9 operations you can use: Addition, subtraction, multiplication, division, modulus,  a special operation, which adds two chosen numbers and multiplies the answer by the second chosen number, an exponentiation operation, a previous function, and a squaring function.

The program will ask you if you want to exit after your first calculation. You can type "y" or "yes" to keep calculating anything else will stop the program.

When you type in your two numbers you want to calculate the program will tell you the answer. For example, "1.0 + 1.0 = 2.0". 

**(UPDATE 1):**

I added a way to see your history of previous calculations and fixed some things to make the calculator easier to use. The history function will show all your past calculations. Here is an example: "1: 4.0 + 4.0 = 8.0". This example shows that your first calculation was, " 4.0 + 4.0 = 8.0". I also changed the calculator to allow decimals so you can use all sorts of numbers now.

**(UPDATE 2):**
There is a new exit function you can now use to break out of the program when choosing an operation. To use this function, type in "12" instead of choosing an operation. I also made sure when choosing an operation you have to pick the right corresponding number. Otherwise, the program will ask you to re-enter a number from 1-13. There are also a few other minor changes overall.

**(UPDATE 3):**
I have added the previous function so you can now use your previous answer from a calculation in a new one. When you select the previous function the program will ask you what operation you want to use with your previous answer. That is if you have a previous answer. If you don't, you will receive the following output: `You have no previous calculation to work with!` and you will be kicked out of the function. Make sure to choose a number from 1-8 (operation numbers). The program will automatically insert your previous answer as your first input and you will only have to input a second number. This includes all operations excluding the squaring function. Your new answer will be saved as your previous answer after you finish the calculation. I also rearranged some of the function numbers so now, previous = 9 and manual = 13. The description of the new function is in the manual and all of the calculations you do in the function are saved to the calculation history.
 
**(UPDATE 4):**
I finally added the function to compute three values at a time. It's called, "Calculate 3 numbers". To use the function just enter "10" when asked to enter your choice of operation at the start of the program. Once you do that, you will have to input an operation number from 1-3 and then enter the three numbers you want to use in your calculation. This function can be used with addition, subtraction, and multiplication only and will not work with anything else. Your calculations are saved to the calculation history and you can use your last answer in the previous function. I also updated the manual and once again switched the operation and function numbers around. Now, Calculate 3 numbers = 10, Calculation history = 11, Exit = 12, and manual = 13. This is most likely the last big update for my calculator project since I'm done working on it for now.

Enjoy the program!

[Calculator.py](https://github.com/user-attachments/files/28811422/Calculator.py)




