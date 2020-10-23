Welcome to the number_to_text wiki!

This project was in response to this post on the AI2 help board ...
https://community.appinventor.mit.edu/t/homework-convert-number-to-its-text/18418

For those who want just to jump to the end of the book, here is the source:
## source
https://github.com/AGetzler/number_to_text/blob/main/number_to_text.aia

The interface is simple, with a Text box to receive a number, a Label to show its English expansion, and a Button to trigger the conversion:

https://github.com/AGetzler/number_to_text/blob/main/Designer.PNG
![](https://github.com/AGetzler/number_to_text/blob/main/Designer.PNG)

The button Click event starts the conversion process:
![](https://github.com/AGetzler/number_to_text/blob/main/when%20btnConvert%20Click.png)

The work of conversion is handled in the **convert** function.
Here is my first attempt at it:
![](https://github.com/AGetzler/number_to_text/blob/main/convert%20with%20float%20problem.png)

Unfortunately, there is a bug in this code that manifests itself only when I get into large negative numbers:

![](https://github.com/AGetzler/number_to_text/blob/main/float_failure.PNG)

Strangely, the conversion starts off well, until it reaches 809 billion.  At that point, it interprets the remainder of the number as eight hundred eleven billion, and wanders off seemingly randomly from there. But when I remove the minus (-) sign, the conversion works perfectly. 

The solution to this problem lies in the inner workings of the blue math **neg** block.  It was converting its input into floating point, with a resulting loss of precision, noticeable only in very large numbers.  So we need an alternative way to handle a leading '-' sign:

![](https://github.com/AGetzler/number_to_text/blob/main/convert.png)

Notice how I only nibble away a little bit of the problem at each step of the development.  It makes testing easier, breaks the big problem down into smaller, easier problems.

This was my first attempt at the **convert_positive** procedure:

### convert_positive (original version)
![](https://github.com/AGetzler/number_to_text/blob/main/convert_positive%20before%20extension%20and%20fractions.png)
It has a repetitive pattern in it as it descends through multiple scale levels.  See below for a better way.

It is accompanied by smaller helper procedures

### convert_power:
![](https://github.com/AGetzler/number_to_text/blob/main/convert_power.png)

Notice that this procedures calls **convert_positive**, so this is recursive, able to handle indefinitely long numbers, until you run out of memory.


### twenty_to_99
![](https://github.com/AGetzler/number_to_text/blob/main/twenty_to_99.png) 

This procedure handles numbers in the range 20 to 99.

### digit
![](https://github.com/AGetzler/number_to_text/blob/main/digit.png)

This procedure handles single digit integers, left of the decimal point.

### convert_positive (final version)
![](https://github.com/AGetzler/number_to_text/blob/main/convert_positive.png)

The final version of **convert_positive** handles decimal points, with different handling of the digits before **(convert_positive_integer)** and after the decimal point **(digits)**.

### digits
![](https://github.com/AGetzler/number_to_text/blob/main/digits.png)
Handling of a sequence of digits is tricky, after the decimal point.  You have to call out every zero, because they are significant, and you need to space out your words.  This procedure is recursive, calling itself.

### convert_positive_integer
![](https://github.com/AGetzler/number_to_text/blob/main/convert_positive_integer.png)




