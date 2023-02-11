### 1.  Explain with an example each when to use a for loop and a while loop
**For Loop:**
A for loop is used when you know the number of iterations you want to perform in advance. For ex, 
consider the following code that prints the numbers from 1 to 10:

    for i in range(1, 11):
    print(i)

in above example the range function generates a sequence of numbers from 1 to 10 (as 1 is lower bound and 11 is upper bound), and the for loop iterates over this sequence.

**While Loop:**
A while loop, on the other hand, is used when the number of iterations is unknown or when the loop needs to continue until a certain condition is met. For ex, consider the following code that prints numbers from 1 to 10, but stops as soon as the value of i becomes 5:

    i = 1
    while i <= 10:
       print(i)
       if i == 5:
          break
       i += 1

in above example, the loop continues as long as the value of i is less than or equal to 10. The break statement is used to stop the loop as soon as i becomes 5.

### 2.  Write a python program to print the sum and product of the first 10 natural numbers using for  and while loop
**The sum and product  of first 10 natural numbers using for loop:**

       sum=0
       prod=1
       for i in range(1,11):
            sum=sum+i
            prod=prod*i 
       print(sum)
       print(prod)

**The sum and product  of first 10 natural numbers using for while:**

       i = 1
       sum=0
       prod=1
       while i <= 10:
            sum=sum+i
            prod=prod*i    
            i += 1
       print(sum)
       print(prod)

### 3. Create a python program to compute the electricity bill for a household. The per-unit charges in rupees are as follows: For the first 100 units, the user will be charged Rs. 4.5 per  unit, for the next 100 units, the user will be charged Rs. 6 per unit, and for the next 100 units, the user will  be charged Rs. 10 per unit, After 300 units and above the user will be charged Rs. 20 per unit. 

     #function to calculate electricity bill 
     def elec_bill_cal(units):
     bill = 0
     if units <= 100:
         bill = units * 4.5
     elif units <= 200:
         bill = 100 * 4.5 + (units - 100) * 6
     elif units <= 300:
         bill = 100 * 4.5 + 100 * 6 + (units - 200) * 10
     else:
         bill = 100 * 4.5 + 100 * 6 + 100 * 10 + (units - 300) * 20
     return bill

     # #accept the units of electricity consumed in a month
     units = int(input("Enter the number of units consumed: "))

     # Calculate and print the electricity bill
     bill = elec_bill_cal(units)
     print("The electricity bill is: Rs.", bill)

### 4. Create a list of numbers from 1 to 100. Use for loop and while loop to calculate the cube of each number and if the cube of that number is divisible by 4 or 5 then append that number in a list and print that list. 

Using for loop:

    # Create a list of numbers from 1 to 100
    numbers =list(range(1, 101))
    cubes = []
    # Calculate the cube of each number and check if it's divisible by 4 or 5
    for num in numbers:
        cube = num ** 3
        if cube % 4 == 0 or cube % 5 == 0:
           cubes.append(cube)
    print(cubes)

Using while loop:

     # Create a list of numbers from 1 to 100
     numbers = list(range(1, 101))
     num = 1
     i = 0
     cubes = []
     # Calculate the cube of each number and check if it's divisible by 4 or 5
     while index < len(numbers):
          cube = num ** 3
          if cube % 4 == 0 or cube % 5 == 0:
              cubes.append(cube)
          num += 1
          i += 1
    print(cubes)

### 5.  Write a program to filter count vowels in the below-given string. String = **"I want to become a data scientist"** 

     string = "I want to become a data scientist"
     count = 0
     for char in string:
      # Check if the character is a vowel (i.e., 'a', 'e', 'i', 'o', or 'u')
         if char in 'aeiouAEIOU':
             count += 1
     # Print the count of vowels
     print("The number of vowels in the string is:", count)

