# Bit-O-Asm-1

* **Date:** 24/12/2026
* **Source:** learn.cylabacademy.org
* **Difficulty:** Easy
---

## 1. Overview
this challenge doesn't contain any binary but an instruction dumb that has the instructions
and we need to figure out what's the final value inside `eax` register
---

## 2. Solution
this one is very easy all we have to do is to look at the instructions where `eax` is used
we will find this instruction `<+15>:    mov    eax,0x30`
so the register is set to 0x30 now all we have to do is convert it to decimal and put it in the flag format academy{x}

**Flag:** `academy{48}`