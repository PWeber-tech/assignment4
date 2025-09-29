# Assignment 4 - Markdown Documentation Assignment
This document is for comparing the format output of C's C99printf and python's print.
> Different outputs can cause errors in other programs that utulize the output.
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

| type | Code C | Output C | Code Py | Output Py |
| ---- | ------ | -------- | ------- | --------- |
| space padded | ```printf("%5d", 32);``` |    32 | 