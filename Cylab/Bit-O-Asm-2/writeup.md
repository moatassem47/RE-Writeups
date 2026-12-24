# Bit-O-Asm-2
* **Date:** 24/12/2026
* **Source:** learn.cylabacademy.org
* **Difficulty:** Easy
---

## 1. Overview

like the previous challenge we have to know the value of `eax`
---

## 2. Solution
Just like the previous one we looked at the instruction where `eax` was used and it's this one
`<+22>:    mov    eax,DWORD PTR [rbp-0x4]`
this time we have to examine another instruction to know what's inside the address `rbp-0x4`
here: `<+15>:    mov    DWORD PTR [rbp-0x4],0x9fe1a`
the value 0x94e1a is moved into the address so after converting it it's the number 654874 in decimal and that's our answer 
---
**Flag:** `academy{654874}`
