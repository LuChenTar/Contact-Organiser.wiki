##### The checkAll method must return the boolean value based on the following:

The first name, last name and phone number attributes must the filled or it will return false.
The phone number and postal code(if filled) are numeric.
The email has the formatting of “user@abc.com” which means it must contain “@” and ended with  “.com” .
The birthday has to satisfy the rule of natural calendar date.
    
**a. If a year which is not a leap year(365 days)**
<br />1. for month January, March, May, July, August, October, December, they have 31 days.
<br />     for month April, June, September, November, they have 30 days.
<br />     for month February, it has 28 days.

**b. If a year which is a leap year(366 days)**
<br />1. for month January, March, May, July, August, October, December, they have 31 days.
<br />     for month April, June, September, November, they have 30 days.
<br />     for month February, it has 29 days.
+ The birthday has to satisfy the formatting of dd/mm/yyyy which mean it has to be 8 digits.

######Test Plan:

Only test one factor may lead to return false each time.

**Case which empty input leads false.**
* *Test case 1*.  If first name is not input.
* *Test case 2*.  If last name is not input.
* *Test case 3*.  If the phone number is not input.

**Case which non-numeric input leads false.**
* *Test case 4*.  If the phone number is not numeric.
* *Test case 5*.  If the postal code filled, then it is false when it is not numeric.

**Case which wrong formatting leads false.**
* *Test case 6*. If the email does not end with “.com”.
* *Test case 7*. If the email does not contain @.
* *Test case 8*. If the number of digits for the birthday is not 8
* *Test case 9*. If the order of day, month or year is wrong for birthday.

**Case which content of input is wrong**
* *Test case 10*: for month: January, March, May, July, August, October, December they have more than 31 day.
* *Test case 11*: for month: April, June, September, November they have more than 30 days.
* *Test case 12*: for a non-leap year: February has more than 29 days.
* *Test case 13*: for a leap year: February has more than 28 days.