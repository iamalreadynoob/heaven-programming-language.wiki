# Purpose

**gui** library makes faster generating gui in Java.

***

# Template Creating

`gui >> launch varTypes varNames varFrames frameNames`

* **varTypes**, **varNames** and **frameNames** are **listastext** and **varFrames** is **listasnum**.
* **varTypes** must include Swing component names.
* It is not recommended to use **frame**, **color** and **isVisible** names inside **varNames** and **frameNames**. **varFrames** must contain indexes of frame objects inside **frameNames**.
* There must be a ‘**main**’ named frame inside **frameNames**.