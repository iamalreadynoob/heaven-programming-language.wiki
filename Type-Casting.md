* Data type is casted from one to another by using `type` command.
* There are two patterns which are allowed:

***

## Pattern 1

`/type var1 as type = var2`

### Heaven Example
```
@num beta = 3
@fnum sigma = empty

/type beta as fnum = sigma
```

### Java Equivalent
```java
Integer beta = 3;
Double sigma = null;
sigma = (double) beta;
``` 

## Pattern 2

`/type var1 as type = @new var2`

### Heaven Example
```
@num beta = 76
/type beta as fnum = @new sigma
```

### Java Equivalent
```
Integer beta = 76;
Double sigma = (double) beta;
```