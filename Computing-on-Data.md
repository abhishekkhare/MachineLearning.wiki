-  12 A = [1 2; 3 4;5 6]
   13 B = [11 12; 13 14;15 16]
   14 C = [1 1; 2 2]
   15 A*C
   16 A .* B
   17 A .^ 2
   18 v = [1; 2; 3]
   19 1 ./ v
   20 1 ./ A
   21 log(v)
   22 exp(v)
   23 abs(v)
   24 abs([-1; -3; 2])
   25 -v
   26 -1 * v
   27 v + ones(length(v),1)
   28 v + ones(3,2)
   29 ones(3,1)
   30 v +1
   31 A
   32 A'
   33 a = [1 15 2 0.5]
   34 val = max(a)
   35 [val,ind] = max(a)
   36 max(A)
   37 a
   38 a < 3
   39 find(a<3)
   40 A = magic(3)
   41 [r,c] = find(A >=7)
   42 A(2,3)
   43 sum(a)
   44 prod(a)
   45 floor(a)
   46 ceil(a)
   47 rand(3)
   48 max(rand(3),rand(3))
   49 A
   50 max(A,[],1)
   51 max(A,[],2)
   52 max(A)
   53 max(max(A))
   54 max((A(:))
   55 )
   56 max((A(:)))
   57 A = magic(9)
   58 sum(A,1)
   59 sum(A,2)
   60 eye(9)
   61 A .* eye(9)
   62 sum(sum(A.*eye(p)))
   63 sum(sum(A.*eye(9)))
   64 sum(sum(A.*fleye(9)))
   65 flipup(eye(9))
   66 flipud(eye(9))
   67 sum(sum(A.*flipud(eye(9))))
   68 history
   69 A = magic(3)
   70 pinv(A)
   71 1 ./ A
   72 pinv(A) * A