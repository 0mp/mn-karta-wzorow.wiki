```octave
function d = mydet(A)
if (length(A) == 2)
    d = A(1,1) * A(2,2) - A(1,2) * A(2,1);
else
    d = 0;
    N = length(A);
    for i=1:N
        if (mod(i, 2) == 1)
            m = 1;
        else
            m = -1;
        endif
        if (i == 1)
            d += m * A(1,i) * mydet(A(2:N, i+1:N));
        elseif (i == N)
            d += m * A(1,i) * mydet(A(2:N, 1:i-1));
        else
            C = A(2:N, 1:i-1);
            D = A(2:N, i+1:N);
            d += m * A(1,i) * mydet(C,D);
        endif
    endfor
endif
endfunction
```