* **Elementary Operations:**
>> 5+6

ans =  11

>> 3-2

ans =  1

>> 5*2

ans =  10

>> 1/2

ans =  0.50000

>> 2^6

ans =  64

* **Logical Operations:**

>>  1== 2

ans = 0

>> 1 == 2

ans = 0

>> 1 ~= 2

ans =  1

>> 1 && 0

ans = 0

>> 1 || 0

ans =  1

>> xor(1,0)

ans =  1


* **Variables:**

>> a = 3

a =  3

>> a = 3; %semicolon suppresses output

>> b = 'hi'

b = hi

>> c = (3>=1)

c =  1

>> a = pi

a =  3.1416

>> a
a =  3.1416

>> disp(a)
 3.1416

>> format long

>> a

a =  3.14159265358979

>> format short

>> a

a =  3.1416

* **Matrix and Vectors:**

>> A = [1 2; 3 4; 4 5]

A =

   1   2

   3   4

   4   5

>> % A is a matrix

>> % ; indicates to got to the next row


>> V = [1 2 3]

V =

   1   2   3

>> V is a row vector

>> V = [1; 2; 3]
V =

   1

   2

   3

>> V is a column vector

>> v = 1:0.1:2 % starts with 1 with increment of 0.1 till 2

v =

    1.0000    1.1000    1.2000    1.3000    1.4000    1.5000    1.6000    1.7000    1.8000    1.9000    2.0000

>> v = 1:6

v =

   1   2   3   4   5   6

w = -6 + sqrt(10)*(randn(1,10000));

hist(w)

hist(w,50)

>> eye(4)
ans =

Diagonal Matrix

   1   0   0   0

   0   1   0   0

   0   0   1   0

   0   0   0   1


>> I = eye(4)
I =

Diagonal Matrix

   1   0   0   0

   0   1   0   0

   0   0   1   0

   0   0   0   1


>> I = eye(6)
I =

Diagonal Matrix

   1   0   0   0   0   0

   0   1   0   0   0   0

   0   0   1   0   0   0

   0   0   0   1   0   0

   0   0   0   0   1   0

   0   0   0   0   0   1


>> help eye