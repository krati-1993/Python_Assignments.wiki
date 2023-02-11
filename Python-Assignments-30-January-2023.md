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

