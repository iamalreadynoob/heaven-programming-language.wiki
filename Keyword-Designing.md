Defining client defined keywords are allowed in Heaven. They must define as global. The general pattern of **rule** command is:

```
/rule
    //code
/pattern
    //code equivalent in Heaven
/keyword-name
```
As it seems, **rule** has two parts: **pattern** section and **equivalent** section.

***

# Placeholders

Placeholders are designed to make rules transparent for different datatypes and variables. They are used in both of two parts of a rule.

## Var Placeholder

* Var placeholder has **var + n** pattern. n value starts from 0 and increases one by one. That point is quite important in naming, n cannot be chose randomly.

## Auto Placeholder

* Auto placeholder has **auto + n** pattern. **auto** is only used inside equivalent section. n value starts from 0 and increases one by one. That point is quite important in naming, n cannot be chose randomly.

***

# Example

```
/rule
    var0 matches var1 = var2
/pattern
    @truth var2 = empty
    
    if var0.equals(var1)
        var2 = true
    end

    else
        var2 = false
    end
/matches
```