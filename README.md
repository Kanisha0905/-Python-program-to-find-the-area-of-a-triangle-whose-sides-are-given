# -Python-program-to-find-the-area-of-a-triangle-whose-sides-are-given
import math
a = float(input("Enter the length of side a: "))
b = float(input("Enter the length of side b: "))
c = float(input("Enter the length of side c: "))
s = (a+b+c)/2
area = math.sqrt(s*(s-a)*(s-b)*(s-c))
print(" Area of the triangle is: ", area)

Enter the length of side a: 6
Enter the length of side b: 7
Enter the length of side c: 8
 Area of the triangle is:  20.33316256758894
