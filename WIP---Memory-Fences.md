```S
_Z8just4FunPiS_:
        addi    sp, sp, -48      // Reserve space on stack for variables
        s32i.n  a15, sp, 44      // Backup current copy of a15 to stack
        mov.n   a15, sp          // Move new stack pointer into a15 to use as base register
        s32i.n  a2, a15, 16      // Save pointer "a" (arg1) on the stack
        s32i.n  a3, a15, 20      // Save pointer "b" (arg2) on the stack
        l32i.n  a2, a15, 16      // Load pointer "a" from stack into register a2
        l32i.n  a2, a2, 0        // Load value pointed to by register a2 into register a2
        s32i.n  a2, a15, 0       // Save value in a2 (result) to stack

        rsil a2,15               // Disable interrupts
        s32i.n  a2, a15, 4       // Save register PS to stack +4
        l32i.n  a2, a15, 4       // Load into a2 value of PS from stack
        s32i.n  a2, a15, 8       // Save register PS to stack , again +8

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