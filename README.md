# Assignment 4 - Markdown Documentation Assignment
This document is for comparing the format output of C's C99printf and python's print.
> Different outputs can cause errors in other programs that utilize the output.
![Python vs C](https://static0.makeuseofimages.com/wordpress/wp-content/uploads/2021/12/c-programming-vs-python-programming.jpg?q=50&fit=crop&w=1488&h=837&dpr=1.5)
## Integer Formatting
### C99 printf
<b>Example code</b>
```
printf("%5d", 32);
printf("+5d", 32);
printf("%05d\n", 32);
```
<b>Example output:</b>
```
   32
32   
00032
```
### Python print
<b>Old style formatting</b>
```
print("%5d", 32)
print("%+5d", 32)
print("%05d", 32)
```
<b>F-strings</b>
```
print(f"{32:5}")
print(f"{32:+5}")
print(f"{32:05}")
```
<b>Output</b>
```
   32
  +32
00032
```
---
## Floating Format
### C99 printf
<b>Example code</b>
```
printf("%8.2f\n", 3.14159);
printf("%+8.2f\n", 3.14159);
printf("%08.2f\n", 3.14159);
printf("%e\n", );
```
<b>Example output:</b>
```
    3.14
3.14    
00003.14
3.141590e+00
```
### Python print
<b>Old style formatting</b>
```
print("%8.2f" % 3.14159)
print("%+8.2f" % 3.14159)
print("%08.2f" % 3.14159)
print("%e" % 3.14159)
```
<b>F-strings</b>
```
print(f"{3.14159:8.2f}")
print(f"{3.14159:8.2+f}")
print(f"{3.14159:08.2f}")
print(f"{3.14159:e}")
```
<b>Output</b>
```
    3.14
3.14    
00003.14
3.141590e+00
```
---
## String Formatting
### C99 printf
<b>Example Code</b>
```
char *s = "Hello";
printf("%-10s!\n", s); // left-aligned, width 10
printf("%10s!\n", s);
```
<b>Output</b>
```
Hello     !
     Hello!
```
### Python Print

<b>Old Style formatting</b>
```
s = "Hello"
print("%-10s!" % s)
print("%10s!" % s)
```
<b>F-strings</b>
```
s = "Hello"
print(f"{s:<10}!")
print(f"{s:>10}!")
print(f"{s:^10}!")
```
<b>Output</b>
```
Hello     !
     Hello!
   Hello  !
```
---
## Analysis
We can see here that the code and resulting outputs between C's C99 printf and python are actually fairly similiar. This is because python is built on top of C, making the code very similiar. The old output is so similiar that sometimes you aren't able to tell the difference between the C and python code. 
| type | Code C  | Code Py | Output |
| ---- | ------ | ------- | --------- |
| int | ```printf("%d", 32);``` | ```print(f"{32:2}")``` | 32 |
| float | ```printf("%4.2f\n", 3.14159);``` | ```print(f"{3.14159:4.2f}")``` | 3.14 | 
| string | ```printf("%-5s!\n", "Hello");``` | ```print(f"{"Hello":<5}!"``` | Hello! |

### Sources
C99 printf reference
e.g., https://en.cppreference.com/w/c/io/fprintf<br>
Python old-style % formatting
e.g., https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting<br>
Python f-strings
e.g., https://docs.python.org/3/reference/lexical_analysis.html#f-strings
