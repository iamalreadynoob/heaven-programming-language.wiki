## If Statement

```
if condition
//code
end
```

### Heaven Example
```
if 3 < 4
    @text anime = "Attack On Titan"
end
```

### Java Equivalent
```java
if (3 < 4)
{
    String anime = "Attack On Titan";
}
```

***

## Else If Statement

```
elif condition
//code
end
```

### Heaven Example
```
elif 3 < 4
    @text anime = "Neon Genesis Evangelion"
end
```

### Java Equivalent
```java
else if (3 < 4)
{
    String anime = "Neon Genesis Evangelion";
}
```

***

## Else Statement

```
else
//code
end
```

### Heaven Example
```
else
    @text anime = "Vinland Saga"
end
```

### Java Equivalent
```java
else
{
    String anime = "Vinland Saga";
}
```

***

## Switch - Case

```
acc var

let val1
//code
block

let val2
//code
block

let val3
//code
block

finish
```

* **acc** stands for **according to**.

### Heaven Example
```
@num destiny = 5

acc destiny

let 4
    destiny = 8
block

let 5
    destiny = 10
block

let 6
    destiny = 12
block

finish
```

### Java Equivalent
```java
Integer destiny = 5;

switch (destiny)
{
case 4: destiny = 8; break;
case 5: destiny = 10; break;
case 6: destiny = 12; break;
}
```