* In Heaven, a **relation bridge** can be established between **num**, **lnum** and **fnum** variables. To do that, **/relation** command must be used.

* In relation bridges one variable's change affects the other one. Affected variable is called **related** and the other one is called as **coefficient**.

* A variable can be coefficient for more than one related variables, that thing is allowed.

* Building a bridge is called **connecting** and burning is called **disconnecting**.

***

# Connecting

`/relation connect var1 var2 as equivalence`

* **var1** is coefficient and **var2** is related.

* The bridge can be redefined by using same command once again.

## Example

```
@num alpha, beta = 13, 17
/relation connect alpha beta as alpha + 7
```

***

# Disconnecting

`/relation disconnect var1 var2`

* **var1** is coefficient and **var2** is related.

***

# Dynamic Variable Behaviors

* For dynamic variable behaviors, bridge building is not only enough byself. During new value assigning, the "!" mark must be added before the coefficient's name. Otherwise, any dynamic processes are not executed. 

## Example - 1

```
@num sigma, beta = 27, 18
/relation connect sigma beta as beta - (sigma / 2)

sigma += 3
io >> out _beta
```
It prints out **18**.

## Example - 2

```
@num sigma, beta = 27, 18
/relation connect sigma beta as beta - (sigma / 2)

!sigma += 3
io >> out _beta
```
It prints out **3**.