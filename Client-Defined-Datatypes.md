Heaven allows creating new datatype structures by using **build** command. The build block for a new datatype must be defined as global. Here is the pattern:

```
/build
    @type var
    //each line must be defined just one variable.
/datatype-name
```

Getter and setter methods are automatically created when a build block is declared. These methods have this exact pattern:

`setvarname`

`getvarname`

***

## Example

```
/call
    io
/them

/build
    @text name
    @text surname
    @num age
/person

$main
    @text wName, wSurname = "Edgar Allen" "Poe"
    @num old = 42

    @person writer = wName, wSurname, old
    io >> out _writer.getwName()
$done
```