# Program-71
def fact(n):
    if n==1:
        f=1
    else:
        f = n * fact(n-1)
    return f
num = int(input("Enter an integer: "))
result = fact(num)
print("The factorial of", num, " is: ", result)
output
5 × 4 × 3 × 2 × 1 = 120
The factorial of 5 is: 120
