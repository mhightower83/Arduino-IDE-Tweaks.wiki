So far I have found this issue often defined in abstract terms with weak examples.

Initial References:
https://people.cs.pitt.edu/~xianeizhang/notes/cpp11_mem.html
https://github.com/esp8266/Arduino/issues/615 - more to do with IRQs enable/disable

```S
_Z8just4FunPiS_:
        addi    sp, sp, -48      // sp = sp - 48;           // Reserve space on stack for variables
        s32i.n  a15, sp, 44      // *((int*)&sp[44]) = a15; // Backup reg a15 to stack
        mov.n   a15, sp          // a15 = sp;               // a15 will be used as a base pointer
        s32i.n  a2, a15, 16      // *((int*)&sp[16]) = a2;  // save "a" (arg1) on the stack
        s32i.n  a3, a15, 20      // *((int*)&sp[20]) = a3;  // save "b" (arg2) on the stack
        l32i.n  a2, a15, 16      // a2 = *((int*)&a15[16]); // Load pointer "a" from stack into register a2
        l32i.n  a2, a2, 0        // a2 = *(int*)a2;         // effectivly a2 = *a;
        s32i.n  a2, a15, 0       // *(int*)a15 = a2;        // Save a2 (result) to stack

        rsil a2,15               // a2 = ps;
                                 // ps.intlevel = 15;       // Disable interrupts
        s32i.n  a2, a15, 4       // *((int*)&a15[4]) = a2;  // Save previous intlevel in ps
        l32i.n  a2, a15, 4       // a2 = *((int*)&a15[4]);  // Load previous ps into a2
        s32i.n  a2, a15, 8       // *((int*)&a15[8]) = a2;  // Save register PS to stack again new location

        l32i.n  a2, a15, 16      // get saved pointer "a" from stack
        l32i.n  a3, a2, 0        // load value pointed at by a2 into a3
        l32i.n  a2, a15, 20      // get saved pointer "b" from stack
        s32i.n  a3, a2, 0        // save value in a3 (*a) to memory pointed to by a2 (*b) +0
        l32i.n  a2, a15, 8       // Get back PS to restore INTLEVEL

        wsr a2,ps; isync
        l32i.n  a2, a15, 0
        mov.n   sp, a15
        l32i.n  a15, sp, 44
        addi    sp, sp, 48
        ret.n
```