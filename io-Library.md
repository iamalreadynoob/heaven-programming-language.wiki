# Purpose

The main goal of **io** library is supplying communication between computer and client by using console.

***

# Output

## Pattern 1

`io >> out val`

* no need for quote marks for **out** function.

### Heaven Example
```
/call
    io
/them

$main
    io >> out Hello World!
$done
```

## Pattern 2

`io >> out _var`

### Heaven Example
```
/call
    io
/them

$main
    @text wave = "Hello!"
    io >> out _wave
$done
```

***

# Input

## Pattern 1

`io >> in = @type var`

### Heaven Example
```
/call
    io
/them

$main
    io >> in = @text answer
$done
```

## Pattern 2

`io >> in = var`

### Heaven Example
```
/call
    io
/them

$main
    @text answer = empty
    io >> in = answer
$done
```

***

# Input with Prompt

There are two different patterns:

`io >> prompt var1 = @type var2`

`io >> prompt var1 = var2`

* var1 is the **prompt** variable. var2 must be a **text** variable.

### Heaven Example
```
/call
    io
/them

$main
    @text message = "What is  your favorite language?"
    io >> prompt message = @text answer
    io >> out I see
$done
```