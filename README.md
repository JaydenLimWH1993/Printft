*This project has been created as part of the 42 curriculum by jalim*

## Description
The purpose of ft_printf is to implement the printf library function in C

It handles the following conversions:
- c: single character
- s: string
- p: pointer address
- d: integer
- i: integer
- u: unsigned integer
- x: lowercase hexadecimal
- X: uppercase hexadecimal
- %: percent sign

## Instructions
Create a main function
Run "make" to compile all files into a file named "libftprintf.a"
Run "cc main.c libftprintf.a" to compile into an executable a.out file

## Resources
https://42-cursus.gitbook.io/guide/1-rank-01/ft_printf \
https://github.com/mcombeau/ft_printf  
https://www.youtube.com/watch?v=Hb2m7htiKWM \
ChatGPT was used to test edge cases

## How it works
ft_printf(): a simplified implementation of printf
helper_function(): calls the appropriate printing function based on the specifier (%, c, s, p, d, i, u, x, X)
ft_putchar(): writes a single character and returns 1
ft_putstr(): prints a string and handles null pointers by printing "(null)"
ft_putnbr(): converts a signed int to decimal and recursively prints each digit
ft_putuint(): converts and prints unsigned ints
ft_puthex(): converts a number to hexadecimal, supporting both lowercase and uppercase casing
ft_putptr(): handles memory addresses, formatting them with the 0x prefix and handling null pointers