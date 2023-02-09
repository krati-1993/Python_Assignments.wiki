### 1. Who developed Python Programming Language?
  Python programming language was developed by Guido van Rossum in the late 1980s. 
  Its was first released on February 20, 1991 as Python 0.9.0. Van Rossum is a Dutch computer programmer known as creator of Python.

### 2. Which type of Programming does Python support? 
  Python is dynamically typed and garbage-collected. It supports multiple programming paradigms, including structured (particularly procedural), 
  object-oriented and functional programming. It is often described as a "batteries included" language due to its comprehensive standard library
  With its simplicity and versatility, Python allows developers to choose the right paradigm for a specific task. 
   * Object-Oriented Programming (OOP) 
   * Imperative programming
   * Functional programming
   * Structured programming
   * Dynamic programming 
   
### 3. Is Python case sensitive when dealing with identifiers? 
  Yes, Python is case-sensitive when it comes to identifiers, such as variables, functions, and class names.
  For ex: the variable names -- **'mydata'** and **'myData'** are considered to be two different variable names in Python .

### 4. What is the correct extension of the Python file? 
   The correct extension for a Python file is '**.py**'. 
   For ex: if you want to create a file called my_first_code.py, you would save it with the '**.py**' extension, indicating that it is a Python file.

### 5. Is Python code compiled or interpreted? 
   Python is an interpreted language, which means that the code is executed line by line; but its a half-true, the python program is first compiled and 
   then interpreted. The compilation part is done first when we execute our code and this will generate byte code and internally this byte code gets 
   converted by the python virtual machine(p.v.m) and executed line by line.

### 6. Name a few blocks of code used to define in Python language? 
   In Python, blocks of code are defined using indentation, unlike other programming languages that use curly braces {} to define code blocks. The 
   following are a few examples of blocks of code in Python:

   **Function definition:** Functions are defined using the def keyword followed by the function name and a pair of parentheses. The code inside the 
     function is indented to define the block of code that belongs to the function.
    
     def myFunc():
     print("Hello World")

   **For loop:** A for loop is used to iterate over a sequence, such as a list or a string. The code inside the loop is indented to define the block of 
     code that should be executed for each iteration.
    
    veg= ['pizza', 'burger', 'pasta']
     for vege in veg:
     print(vege)
    
   **If statement:** An if statement is used to perform a specific action based on a condition. The code inside the if statement is indented to define 
     the block of code that should be executed if the condition is true.
    
     x = 100
       if x > 50:
      print("x is greater than 50")

   These are just a few examples of blocks of code in Python. 

### 7. State a character used to give single-line comments in Python?
   In Python, a single-line comment is indicated by the**'#'** symbol. Anything written after the **'#'** symbol on a line is considered a comment and 
   ignored by the Python interpreter.

      For Ex: 
       # This is a single-line comment in Python
       x = 10 # This is also a single-line comment

  Single-line comments are used to provide explanations or annotations for your code.

### 8. Mention functions which can help us to find the version of python that we are currently working on? 
   The function **sys.version** can help us to find the version of python that we are currently working on.
    
    For Ex: 
        import sys
       print(sys.version)
 
    You can also use **python -V** command to check the version of Python on command line.

### 9. Python supports the creation of anonymous functions at runtime, using a construct called 
     **"lambda"**
     A lambda function is a small, anonymous function in Python that can take any number of arguments but can only have one expression. The lambda 
     keyword is used to create a lambda function, followed by a list of arguments separated by commas and the expression that the function should 
     evaluate.
     For Ex: 
        double = lambda x: x * 3
        print(double(5)) # Output 15

### 10. What does pip stand for python? 
    **"pip"** stands for "Pip Installs Packages". It is a package manager for Python, used to install and manage software packages written in Python.
      
     For Ex: pip install <package_name>

### 11. Mention a few built-in functions in python?
    Python has many built-in functions that you can use to perform various operations. Here are some of the most commonly used built-in functions in 
    Python:
    **print():** used to display text or the result of a calculation to the console
    **str():** used to convert a value to a string
    **min():** used to find the minimum value in a collection
    **type():** used to determine the type of a value
    **range():** used to generate a sequence of numbers.

### 12. What is the maximum possible length of an identifier in Python? 
   In Python, there is no fixed limit on the length of an identifier, meaning that an identifier can have an arbitrarily long name. However, it is 
   important to keep in mind that longer names can make the code harder to read and maintain, so it is generally recommended to keep identifier names 
   relatively short and descriptive.

### 13. What are the benefits of using Python? 
  Python has become a popular programming language due to its versatility, simplicity, and ease of use. Here are some of the benefits of using Python:

   **Easy to Learn and Use:** Python has a simple and straightforward syntax, making it easy for beginners to learn and use.

   **Versatile:** Python can be used for a wide range of tasks, such as web development, scientific computing, data analysis, artificial intelligence, 
    and more.

   **Large Community:** Python has a large and active community of users, which means that there is a wealth of resources and support available for those 
   who need help or want to contribute to the development of the language.

   **Rich Standard Library:** Python has a large standard library, which includes modules for file I/O, regular expressions, internet protocols, and many 
   other tasks. This makes it easy to perform common programming tasks without having to write a lot of code.

   **Dynamic Typing:** Python uses dynamic typing, meaning that you don't need to specify the type of a variable when declaring it. This makes the code 
   easier to write and maintain, as well as more flexible.

   **Cross-Platform:** Python can run on any operating system, including Windows, Mac, and Linux, making it a cross-platform language.

   **High-Level Language:** Python is a high-level language, which means that it provides a higher-level of abstraction from the underlying hardware than 
   low-level languages like C and assembly. This makes the code easier to read and maintain, and also reduces the risk of certain types of bugs.

### 14. How is memory managed in Python? 
   * Memory in Python is managed by Python private heap space. All Python objects and data structures are located in a private heap. This private heap is 
      taken care of by Python Interpreter itself, and a programmer doesn’t have access to this private heap.
   * Python memory manager takes care of the allocation of Python private heap space.
   * Memory for Python private heap space is made available by Python’s in-built garbage collector, which recycles and frees up all the unused memory.

### 15. How to install Python on Windows and set path variables? 16. Is indentation required in python?
  To install Python on Windows and set the path variables, you can follow these steps:

   1. Download the Python installer from the official Python website: https://www.python.org/
   2. Run the installer and follow the on-screen instructions to install Python.
   3. After the installation is complete, you can add Python to your system PATH by following these steps:
       * Go to the Start menu and search for "Environment Variables".
       * Click on "Edit the system environment variables".
       * Click on the "Environment Variables" button.
       * Under "System Variables", scroll down and find the "Path" variable, then click "Edit".
       * Click "New" and add the path to your Python installation, which is typically located in the "C:\PythonXX\python.exe" directory (where XX is the 
         version number of Python you have installed).
       * Click OK to save the changes and close the dialog boxes.
    Once the path is set, you should be able to run Python from the command prompt by typing "python" and pressing Enter.

### 16. Is indentation required in python? 
   Yes, indentation is required in Python. Unlike other programming languages that use curly braces or other symbols to define blocks of code, Python 
   uses indentation to define blocks of code. This means that you need to use a consistent indentation level for all lines of code in a block, and a 
   different indentation level for code in a different block. This makes the code more readable and helps to avoid common programming errors, as it makes 
   it easy to see which lines of code belong to which block.
















