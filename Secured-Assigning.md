* Assigning new value for **num**, **lnum** and **fnum** might be tricky. Because, there is used traditional way like in Java. 
* However, with **/a** command that process can be handled with more safer way.
* The pattern is `/a var = val`

***

## Situation in num

### Heaven Example With Traditional Way

```
@num temp = empty
num = 3
```

### Heaven Example With Secured Assigning

```
@num temp = empty
/a temp = 3.7
```

### Java Equivalent
```java
Integer temp = null;
temp = 3;
```

***

## Situation in fnum

### Heaven Example With Traditional Way
```
@fnum temp = empty
temp = 3.0
```

### Heaven Example With Secured Assigning
```
@fnum temp = empty
/a temp = 3
```

### Java Equivalent
```java
Double temp = null;
temp = 3.0;
```

***

## Situation in lnum

### Heaven Example With Traditional Way
```
@lnum temp = empty
temp = 3L
```

### Heaven Example With Secured Assigning
```
@lnum temp = empty
/a temp = 3
```

### Java Equivalent
```java
Long temp = null;
temp = 3L;
```