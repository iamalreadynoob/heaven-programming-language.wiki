# Purpose

To supply basic communication between algorithm and any text files.

***

# Writing

`files >> write path var`

* **var** type must be **listastext**.
* **path** can be either **val** or **_var**.

* If path is **val** then it should not contain these characters:
> * white space
> * @
> * "
> * ,
> * {
> * }
> * \
> * $
> * \>
> * \<
> * ;

***

# Reading

* There are three allowed patterns:

`files >> read path`
* this pattern prints out the whole file on console.

`files >> read path = var`

`files >> read path = @type var`

* **var** type must be **listastext**.
* **path** can be either **val** or **_var**.

* If path is **val** then it should not contain these characters:
> * white space
> * @
> * "
> * ,
> * {
> * }
> * \
> * $
> * \>
> * \<
> * ;

# Appending

`files >> append path var`

* **var** type must be **listastext** or **text**.
* **path** can be either **val** or **_var**.

* If path is **val** then it should not contain these characters:
> * white space
> * @
> * "
> * ,
> * {
> * }
> * \
> * $
> * \>
> * \<
> * ;
