# Purpose

* **lists** supplies basic functionalities for lists.
* Also, to assign a list, firstly **lists** library must be called.

***

# Set Item

* There are two different patterns:

`lists >> set at index in list _var`

`lists >> set at index in list val`

* Putting inside quote marks isn't required for if **val** is **text**
* **index** variable/value must be **num**

### Heaven example
```
/call
    lists
/them

$main
    @listasnum ages = {17, 19, 20}
    lists >> set at 0 in ages 18
$done
```

***

# Get Item

* There are two patterns:

`lists >> get at index in list = @type var`

`lists >> get at index in list = var`

* **index** variable/value must be **num**

### Heaven Example
```
/call
    lists
/them

$main
    @text suggestion = empty
    @listastext shows = {24, Homeland, Citadel, The Night Agent}

    list >> get at 1 in shows = suggestion
$done
```

***

# Add Item

* There are two patterns:

`lists >> add in list _var`

`lists >> add in list val`

* Putting inside quote marks isn't required for if **val** is **text**
* **index** variable/value must be **num**

***

# Remove Item

`lists >> remove at index in list`

* **index** variable/value must be **num**

### Heaven Example
```
/call
    lists
/them

$main
    @listastext watchList = {American Psycho, Nightcrawler, Taxi Driver}
    lists >> remove at 0 in watchList
$done
```