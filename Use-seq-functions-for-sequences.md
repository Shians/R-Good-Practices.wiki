Common for-loops have the the following pattern

```
for (i in 1:length(x)) {
    ...
}
```

This can be used to iterated for each element of x and is seemingly too simple to fail. Unfortunately this harbours a dangerous bug, for the case when length(x) is 0, the program will loop twice corresponding to the vector c(1, 0) rather than 0 times as most would expect.
The solution to this is to use the seq family of functions that come with base R. By using `seq_len()` or `seq_along()` you can avoid the bug with 0 length variables. 

```
x <- numeric(0)
1:length(x)         # returns c(1, 0)
seq_len(length(x))  # returns integer(0)
seq_along(x)        # returns integer(0)
```

For list and vectors seq_along makes the most sense, with data frames and matrices you may wish to use seq_len along with ncol or nrow.