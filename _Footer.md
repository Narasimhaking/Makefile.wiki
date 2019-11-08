
**# How to pass or define pre-processor macro in command line ??**

-D compiler option can allow to pass or define pre-processor macro in command line

EX - sample.c

#include<stdio.h>

`int main(){`
	
	`#ifdef TEST`
	`printf("TEST hello world\n");`
	`#endif	`
	
	`#ifdef TEST2`
	`printf("TEST2 hello world\n");	`
	`#endif`
	
	`#ifdef TEST3`
	`printf("TEST3 hello world\n");	`
	`#endif`
`}`
 
Then pass below command while compiling the sample.c file

`gcc -DTEST -o sample sample.c`

Result

`TEST hello world`



