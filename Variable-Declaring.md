* There are **three** allowed patterns for variable declaring:

***

## Pattern 1

`@type var = empty`

* null and void keywords are represented with empty.

### Heaven Example
```
@num test = empty
```

### Java Equivalent
```java
Integer test = null;
```

***

## Pattern 2

`@type var = val`

### Heaven Example
```
@fnum test = 3.7
```

### Java Equivalent
```java 
Double test = 3.7;
```

***

## Pattern 3

* In Heaven, multiple assigning at once is allowed.

`@type var1, var2, var3 = val1, val2, val3`

### Heaven Example
```
@truth temp1, temp2, temp3 = true, false, true
```

### Java Equivalent
```java
Boolean temp1 = true;
Boolean temp2 = false;
Boolean temp3 = true;
```

***

## Global Variables

* Global variables are declared & assigned with the same way.