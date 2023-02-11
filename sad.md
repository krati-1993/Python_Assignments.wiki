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

