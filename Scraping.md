# Purpose

**scraping** library provides web scraping functionalities which is integrated with Selenium.

***

# Launching

`scraping >> launch driverPath driverType`

**driverPath** and **driverType** might be **text** **_var** or **val**.

**driverType** takes these text values: 
* chrome
* edge
* explorer
* firefox
* safari

***

# Searching Web Pages

`scraping >> go url`

**url** might be **text** **_var** or **val**.

***

# Getting Web Elements

`scraping >> get xpath = @type element(s)`

**xpath** might be **text** **val** or **_var**. The allowed **type**s are **wobj** and **listaswobj**.

***

# Getting Text From Web Elements

`scraping >> getText element(s) = @type name`

`scraping >> getText element(s) = name` 

**getText** method returns **text** or **listastext**. **element(s)** might be **wobj** or **listaswobj**.

***

# Waiting

`scraping >> wait xpath`

**xpath** might be **text** **val** or **_var**.

***

# Clicking

`scraping >> click element`

**element** must be **wobj**.

***

# Web Driver Closing

`scraping >> close`

***

# Sending Data

`scraping >> send element data`

**element** must be **wobj**. **data** part is written with the syntax of selenium in Java.