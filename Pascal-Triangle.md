Pascal's triangle is a triangular array of the binomial coefficients.

`C(n,k+1) = C(n,k) * (n-k) / (k+1)`

```
                             1
                         1       2
                     1       4       4
                 1       6       12      8
             1       8       24      32      16
         1       10      40      80      80       32
     1       12      60      160     240     192       64
 1       14      84      280     560     672      448       128
```

# Assignation

Calculate a row in pascal's triangle given the n-th, being n between 0 and 5000000.