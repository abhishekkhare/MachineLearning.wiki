>> A
error: 'A' undefined near line 1 column 1
>> A = [1 2; 3 4; 5 6]
A =

   1   2
   3   4
   5   6

>> size(A)
ans =

   3   2

>>
>> % size itself returns a matrix
>>
>> size(A,1) % returns number of rows
ans =  3
>> size(A,2) % returns number of columns
ans =  2
>>
>>
>> v = [1 2 3 4]
v =

   1   2   3   4

>> size(v)
ans =

   1   4

>> length(v)
ans =  4
>>
>>
>> lenght(A) % gives the longer dimensions, but usually it is applied to vectors only
error: 'lenght' undefined near line 1 column 1
>> lenght(A) % gives the longer dimensions, but usually it is applied to vectors only
error: 'lenght' undefined near line 1 column 1
>>
>>
>> length(A) % gives the longer dimensions, but usually it is applied to vectors only
ans =  3
>>

**Load data from File System**
- cd 'Data Science/Machine_Learning_Stanford_University/Course/Week2/
- cd 'Data Science/Machine_Learning_Stanford_University/Course/Week2/'
- pwd
- clear
- load featurex.dat 
- load('featurex.dat') 
- who
- featurex
- size(featurex)
- load('priceY.dat')
- who
- pricey
- priceY
- size(priceY)
- whos
- clear featurex
- whos
- v = priceY(1:10)
- whos
- v
- save hello.mat v;
- clear
- load hello.mat
- v
- save hello.txt v ascii;
- save hello.txt v -ascii;
- a =[1 2;3 4;5 6]
- a(3,2)
- a(2:)
- a(2,:)
- a(:,2)
- A([1,3],:)
- a([1,3],:)
- a
- % everything from 1st and 3rd row and all columns
- A(:,2) = [11;12;13]
- a(:,2) = [11;12;13]
- a = [a,[100;101;102]]
- size(a)
- a(:)
- a = [1 2;3 4;5 6]
- b = [11 12;13 14;15 16]
- c = [a b]
   99 c = [a;b]
  100 c = [a,b]


