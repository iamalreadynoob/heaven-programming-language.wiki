* In Heaven programming language, the traditional map pattern which is **key, value** has been expanded as the way that allows the conducting more than one value set with single map by using one key.

* To reach map commands, firstly **map** library should be imported.

* When a text parameter is requested, the pasted argument must be **var**, not **val**.

***

## Creating

`/map create mapName keyType valType...`

### Heaven Example

```
/map create test num lnum text
```

***

## Item Adding

`/map put mapName keyValue val...`

* If there is not enough value input, rest of the value sets are filled with null.

### Heaven Example
```
/map create test num num
/map put test 3 7
```

***

## Item Getting

`/map get mapName keyValue column = var`

`/map get mapName keyValue column = @type var`

* The **column** must be **num**.

### Heaven Example
```
/map create test num num fnum
/map put test 3 4 7.3
/map get test 3 1 = @num magnitude
```

***

## Item Value Changing

`/map set mapName keyValue column newVal`

* The **column** must be num.

### Heaven Example
```
/map create test num num fnum
/map put test 3 4 7.3
/map set test 3 1 3.7
``` 

***

## Item Removing

`/map remove mapName keyValue`

### Heaven Example
```
/map create test num num fnum
/map put test 3 4 7.3
/map remove test 3
```