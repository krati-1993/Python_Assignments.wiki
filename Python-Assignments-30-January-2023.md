### 1. Write a program to accept percentage from the user and display the grade according to the following criteria: 
* If Marks >90 then Grade will be A,
* If Marks >80 and <=90 then Grade will be B
* If Marks >=60 and <=80 then Grade will be C
* If Marks below 60 then Grade will be D 

      #accept percentage from the user and display the grade
      marks = int(input("Enter your Percentage "))
      if marks >= 90:
        print("Your grade is A")
      elif marks > 80 and marks< 90:
        print("Your grade is B")
      elif marks >= 60 and marks <=80 :
        print("Your grade is C")
      else :
        print("Your grade is D")


### 2. Write a program to accept the cost price of a bike and display the road tax to be paid according to the following criteria: 
* If Cost >100000 then Tax will be 15%
* If Cost 50000 and <= 100000 then Tax will be 10%
* If Cost <= 50000 then Tax will be 5% 

      #accept the cost price of a bike and display the road tax
      cost = int(input("Enter the cost price of a bike "))
      if cost > 100000 :
        tax = round((0.15*cost),2)
        print("Your Road tax will be Rs." + str(tax))
      elif cost > 50000 and cost<=100000:
        tax = round((0.10*cost),2)
        print("Your Road tax will be Rs." + str(tax))
      elif cost <= 50000:
        tax = round((0.05*cost),2)
        print("Your Road tax will be Rs." + str(tax))


### 3. Accept any city from the user and display monuments of that city.
* For Delhi is Red Fort 
* For Agra is Taj Mahal 
* For Jaipur is Jal Mahal

      #Accept any city from the user and display monuments of that city
      city = str(input("Enter name of any City"))
      if city == 'Delhi':
        print("Red Fort")
      elif city == 'Agra':
        print("Taj Mahal")
      elif city == 'Jaipur':
        print("Jal Mahal")

### 4. Check how many times a given number can be divided by 3 before it is less than or equal to 10.

     #Accept any number
     num = int(input("Enter a Number"))
     j=0
     while num >= 10:
       j+=1
       num = num/3
       print(j)

### 5. Why and When to Use while Loop in Python give a detailed description with example

While loops are used to repeat a block of code until a certain condition is met, A while loop evaluates the condition. If the condition evaluates to True, the code inside the while loop is executed. Condition is evaluated again. This process continues until the condition is False. When condition evaluates to False, the loop stops.
For Ex:

    # program to display numbers from 1 to 5
    # initialize the variable
     i = 1
     n = 5
    # while loop from i = 1 to 5
      while i <= n:
        print(i)
        i = i + 1

### 6. Use nested while loop to print 3 different pattern. 
Pattern 1.
*  1
*  1 2
*  1 2 3
*  1 2 3 4
*  1 2 3 4 5

       i=1
       while i<=5:
        j=1
        while j<=i:
          print(j,end=" ")
          j=j+1
        print("")
        i=i+1

Pattern 2.
*  1 2 3 4 5
*  1 2 3 4
*  1 2 3
*  1 2 
*  1 

       i=5
       while i>=1:
         j=1
         while j<=i:
            print(j,end=" ")
            j=j+1 
         print("")
         i=i-1

Pattern 3.
*  '*'
*  '* *'
*  '* * *'

       i=1
       while i<=3:
        j=1
        while j<=i:
          print('*',end=" ")
          j=j+1
        print("")
        i=i+1

### 7. Reverse a while loop to display numbers from 10 to 1.

      i=10
      while i>=1:
        print(i,end=" ")
      i=i-1


