* There are three different versions of functions: **Main Functions**, **Void Functions** and **Returnable Functions**.

***

## Main Function

```
$main
//code
$done
```

* Its equivalent in Java:

```java
public static void main(String[] args)
{
//code
}
```

***

## Void Functions

* These methods does not return any value.

```
$empty name @param
//code
$done
```

### Heaven Example - 1
```
$empty addOne @num number
    number += 1
$done
```

### Java Equivalent - 1
```java
private static void addOne(Integer number)
{
    number += 1;
}
```

### Heaven Example - 2
```
$empty doNothing

$done
```

### Java Equivalent - 2
```java
private static void doNothing()
{

}
```

***

## Returnable Functions

* There are two valid patterns:

```
$type name @param
//code
$return val
```

```
$type name @param
//code
$return _var
```

* If the value is text and represented with a variable name, the underscore mark ( _ ) must be put before it. Except, there is no need to use double quotes for texts.

### Heaven Example
```
$num sum @num firstNum @num secondNum

@num total = 0
total = firstNum + secondNum

$return _total
```

### Java Equivalent
```java
private static Integer sum(Integer firstNum, Integer secondNum)
{
    Integer total = 0;
    total += firstNum + secondNum;

    return total;
}
```