* Instead **for** and **while** keywords, only **loop** is used in Heaven.

***

## For Loop

```
loop type var = val; condition; iteration
//code
end
```

### Heaven Example
```
@num test = 20;

loop num i = 0; i < 10; i++
    test += i
end
```

### Java Equivalent
```java
Integer test = 20;

for (Integer i = 0; i < 10; i++)
{
    test += i;
}
```

***

## While Loop

```
loop condition
//code
end
```

### Heaven Example
```
@num test = 20

loop test < 100
    test += 5
end
```

### Java Equivalent
```java
Integer test = 20;

while (test < 100)
{
   test += 5;
}
```

***

## For - Each Loop

```
loop type var in list
//code
end
```

### Heaven Example
```
@listasnum willAdd = {3, 4, 5}
@num total = 0

loop num add in willAdd
    total += add
end
```

### Java Equivalent
```java
ArrayList<Integer> willAdd = new ArrayList<>();
willAdd.add(3);
willAdd.add(4);
willAdd.add(5);

Integer total = 0;

for (Integer add: willAdd)
{
    total += add;
}
```