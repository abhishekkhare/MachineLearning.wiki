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