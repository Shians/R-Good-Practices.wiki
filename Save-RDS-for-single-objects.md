When operations take a long time to perform, it makes sense to save their results to avoid doing the work again in the future. The standard way people do this is using save:

```
x <- runif(100000000)
x <- exp(log(x^1.15))
save(x, file = "data.Rdata")
```

When saving in this way you can load the results back using load:

```
load("data.Rdata")
```

However, when you do this you will create an object x in your workspace, the loaded data retains the name they had when you saved it. 
This is sometimes dangerous as you can potentially silently overwrite other data objects in your workspace.
I would recommend using save and load only if you load in the data at the start of a workflow, so any work done in your scripts will not be overwritten.

The alternative is to use `saveRDS()`:

```
x <- runif(100000000)
x <- exp(log(x^1.15))
saveRDS(x, file = "data.Rds")
```

Then this can be loaded using `readRDS()`:

```
x <- readRDS("data.Rds")
```

This allows you to assign the name of the object you're loading in, giving you better control of how the data is handled and avoids the risk of silently overwriting data. In addition if you're working in RStudio, this will help get around warnings about undeclared variables.

The downside to saveRDS is that you can only save one variable at a time, and the saved objects can sometimes take up more disk space than the equivalent save data object.

For a more performant alternative to this, see the `qs` package.