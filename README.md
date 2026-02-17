# 37.-compute-the-result-when-two-numbers-and-one-operator-is-given-by-user
a=int(input("enter 1st number: "))
b=int(input("enter 2nd number: "))
c=input("enter the operation +,-,/,*: ")
print("the result is : ", end='')
if c=='+':
      print(a+b)
elif c=='-':
      print(a-b)
elif c=='/':
     print(a/b)
elif c=='*':
    print(a*b)
else:
    print("error : wrong operator entered")      





OUTPUT
enter 1st number: 3
enter 2nd number: 2
enter the operation +,-,/,*: 6
the result is : error : wrong operator entered

