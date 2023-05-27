* Lists are equivalent to ArrayList\<String\> in Java. Which means, they are dynamic, not static.
* There are three allowed patterns for list assigning:

***

## Pattern 1

`@type list1 = empty`

### Heaven Example
```
@listasnum list1 = empty
```

### Java Equivalent
```java
ArrayList<Integer> list1 = new ArrayList<>();
```

***

## Pattern 2

`@type list1 = {item1, item2, item3, itemN}`

### Heaven Example
```
@listasfnum list1 = {3.7, 4.8, 7.9, 10.2, 13.0}
```

### Java Equivalent
```java
ArrayList<Double> list1 = new ArrayList<>();

list1.add(3.7);
list1.add(4.8);
list1.add(7.9);
list1.add(10.2);
list1.add(13.0);
```

***

## Pattern 3

`@type list1, list2, list3 = {item1, item2, item3} {item4, item5, item6} {item7, item8, item9}`

### Heaven Example
```
@listasnum list1, list2, list3 = {1, 2, 3} {4, 5, 6} {7, 8, 9}
```

### Java Equivalent
```java
ArrayList<Integer> list1 = new ArrayList<>();
list1.add(1);
list1.add(2);
list1.add(3);

ArrayList<Integer> list2 = new ArrayList<>();
list2.add(4);
list2.add(5);
list2.add(6);

ArrayList<Integer> list3 = new ArrayList<>();
list3.add(7);
list3.add(8);
list3.add(9);
```

***

## Text Lists

If the type is text, there are some extra rules:
* Text values are written without quote marks.
* To add text values, if they include, comma (,) and closing curly bracket ( } ) must be written with ‘ \ ’ symbol.
* If a variable will be added instead of text value, the underscore mark ( _ ) is put on its name.

### Heaven Example
```
@text sigma = "Benjamin Linus"
@listastext people = {_sigma, You\, Me\, Us, Allen Iverson}
```

### Java Equivalent
```java
String sigma = "Benjamin Linus";

ArrayList<String> people = new ArrayList<>();
people.add(sigma);
people.add("You, me, Us");
people.add("Allen Iverson");
```