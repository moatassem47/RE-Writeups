# Bit-O-Asm-2
* **Date:** 24/12/2026
* **Source:** learn.cylabacademy.org
* **Difficulty:** Easy
---

## 1. Overview

like the previous two challenges we have to know the value of `eax`
---

## 2. Solution
in this challenge we have to track and calculate more instructions to get the final value at eax
at first we se these 2 isntructions
`<+15>:    mov    DWORD PTR [rbp-0xc],0x9fe1a`
this one puts the value 0x9fe1a into the address rbp-0xc
`<+22>:    mov    DWORD PTR [rbp-0x8],0x4`
this one puts the value 0x4 into the address rbp-0x8

we then move what's in `[rbp-0xc]` into `eax`
then we multiply `eax` by what's in `[rbp-0x8]`
then we add to `eax` the value 0x1f5 at line 10 and this will be our answer 
the next two instruction
`<+41>:    mov    DWORD PTR [rbp-0x4],eax`
`<+44>:    mov    eax,DWORD PTR [rbp-0x4]`
are just moving `eax` to the address and then moving the same value again into `eax`
---
**Flag:** `academy{2619997}`
