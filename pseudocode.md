# custom language pseudo code - Just For Fun

## Assembly style temperature conversion program

### Just For Fun (JFF) pseudo language - a mix of Python, C, COBOL and code style of Assembly language

```python
prog tempconv
_start:
  input   num, "Enter number:"                            ; input <var>, <prompt>
  input   ctype, "Type (c/f): "
  cmp     ctype, "c"                                      ; compare <var>, <value>
  je      ctof,                                           ; jump to `ctof` proc if <var> == <value>
  jmp     ftoc                                            ; else, jump to `ftoc`
  getch   opt, "Press 'c' to continue.. 'q' to ... quit"  ; prompt to continue
  cmp     opt, "c"                                        ; compare opt to "C"
  je      _start                                          ; jump to _start if == "C"
  jmp     _endprog                                        ; else, jump to program exit
_ctof:                                                    ; celcius to fahrenheit procedure
  mov     result, num                                     ; move `num` value to `result` var, inspired by COBOL
  mul     result, 1.8                                     ; multiply result by 1.8 giving result
  add     result, 32                                      ; add 32 to result
  print   result, "F to C:"                               ; print the result
  getch   opt, "Press 'c' to continue.. 'q' to ... quit"  ; prompt to continue or not
  cmp     opt, "c"
  je      _start
_ftoc:                                                    ; fahrenheit to celcius procedure
  mov     result, num
  sub     result, 32
  div     result, 9
  mul     result, 5
  print   result, "C to F:"
  getch   key, "Press a key..."                           ; get a dummy char, C style
  jmp     _start
_endprog:
  int     0x80
  syscall
end prog tempconv
```
