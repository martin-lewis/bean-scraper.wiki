#Title to File Name

This page details the way in which the program takes the title of a podcast and then makes it compatible with Windows file systems.

Unicode characters with ord values 32-122 are allowed excluding the following:

! replaced with space
" replaced with space
* replaced with space
/ replaced with space
: replaced with space
< replaced with space
> replaced with space
? replaced with space
\ replaced with space
| replaced with space

It then takes that and removes any '.'s or spaces off the end

It then removes any spaces next to another space