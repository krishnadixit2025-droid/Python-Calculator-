# Python-Calculator-
def calculate:
n1 = float(input("Enter first digit:"))
operation = input("Choose (+,-,*,/))
n2 = float(input("Enter second digit:"))
if operation == '+': print(n1 + n2)
elif operation == '-': print(n1 - n2)
elif operation == '*': print(n1 * n2)
elif operation == '/':
if n2 == 0: print("Cannot divide by zero")
else: print(n1 / n2)
else : print("Invalid Operration")

calculate()
