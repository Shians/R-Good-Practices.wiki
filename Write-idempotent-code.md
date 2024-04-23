Code that is idempotent can be applied repeatedly without changing the result past the first application. In scripts where blocks of code may be re-run over and over, it is often very beneficial to write idempotent code. For example if we wanted to extract a column from a data frame:

```
data(iris)
x <- iris
# method 1
x <- x[, 3]
# method 2
x <- x[, "Petal.Length"]
```

The first method can be run once, the second time you attempt to run the code it will fail because there is no third column anymore. The second method by contrast can be run over and over again while giving you the same answer every time.

This is particularly relevant in rmarkdown notebooks where entire blocks are run at once, you will be able to change one line in a block and be able to confidently run the whole block again without worrying about unwanted side-effects.