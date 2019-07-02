### DRAFT - Still editing

### Critical Section Issues on the ESP8266
I think of a _critical section_ as a section of code that needs to be protected from some asynchronous event that would cause the code to be reentered or some element that the _critical section_ code is already working with is accessed or modified, where such access would result in incorrect behavior. Common examples are updating a link list, maintaining a shared counter between foreground and IRQ handler, etc.

I see three cases that need to be handled:
  * quickly set a value atomically
  * run a block of code atomically
  * bit-banging applications

The ESP8266 does not have any atomic instructions. Thus interrupts must be turned off then back on to protect an operation. The ESP8266 has multiple interrupt levels. While there are levels 0 to 15 for the Xtensa architecture, the ESP8266 supposedly only uses up to 2. Thus, a level of 3 would turn off all interrupts. However, people that do bit-banging code, have reported the need to use level 15 to resolve some latency issues. I have not found any information as to what is operating above level 2. (TODO: What INTLEVEL does NMI operate at? Can it be blocked and at what level?)

My thinking at this time is to generally leave blocking up to 15 for bit-banging applications. Do INTLEVEL 3 for the general block of code protection. I'm undecided for quick setting of a variable, maybe do INTLEVEL 3. My general thinking at the moment is that anything operating outside the documented range has the burden of being cautious. They are effectively invisible and need to tread lightly. They must not call on any library that could be protecting itself with an INTLEVEL of 3.

One additional note, because of the need to let the WiFi code run so as not to drop packets, interrupts off should be limited to no more than 10us.

### Don't use ets_intr_lock/unlock

These functions are not documented. They are used in an example in the NONOS SDK without explanation. By their name you would think they were the correct choice for handling a _critical section_; however, they do not do what you think they might. The main problem here is that ets_intr_unlock does not restore the previous state of INTLEVEL. It does a `rsil a2, 0` setting INTLEVEL to 0, effectively interrupts enable. This also makes it useless for the nested lock case.

Currently, in the Arduino ESP8266 Core, I see ets_intr_lock/unlock used to handle critical sections in the _umm_malloc_ and the _lwIP stack_. In the case of _umm_malloc_ when `malloc`, `free`, `calloc`, or `realloc` are called with interrupts off, interrupts are already back on when the function returns.

IMHO [XTOS_SET_MIN_INTLEVEL/XTOS_RESTORE_INTLEVEL](https://github.com/espressif/ESP8266_RTOS_SDK/blob/735111069bab94866b6ee3566144007a91c217f6/components/esp8266/include/xtensa/xtruntime.h#L55-L93) is a superior choice. It keeps or uses the higher INTLEVEL on entry and allows for restoring the original INTLEVEL on exit.

### XTOS_SET_MIN_INTLEVEL and XTOS_RESTORE_INTLEVEL
I like the macros XTOS_SET_MIN_INTLEVEL and XTOS_RESTORE_INTLEVEL for critical code blocks.
The following is an adaptation of XTOS_SET_MIN_INTLEVEL and XTOS_RESTORE_INTLEVEL from [xtruntime.h](https://github.com/espressif/ESP8266_RTOS_SDK/blob/735111069bab94866b6ee3566144007a91c217f6/components/esp8266/include/xtensa/xtruntime.h#L55-L93). I don't think this clipping qualifies as a "... substantial portions of the Software", but just in case [this links to Xtensa's copyright/license](https://github.com/espressif/ESP8266_RTOS_SDK/blob/735111069bab94866b6ee3566144007a91c217f6/components/esp8266/include/xtensa/xtruntime.h#L1-L24).

```cpp
/*
 *  A derivative work from xtensa's xruntime.h
 *
 *  unsigned XTOS_MIN_INTLEVEL(int intlevel);
 *  This macro conditionally sets a new interrupt level,
 *  when 'intlevel' is greater then the interrupt level 
 *  present at the start of the call.
 *  The 'intlevel' parameter must be a constant.
 *  This macro returns a 32-bit value that must be passed to
 *  XTOS_RESTORE_INTLEVEL(unsigned restoreval) to restore 
 *  the previous interrupt level.
 */

#ifndef __STRINGIFY
#define __STRINGIFY(a) #a
#endif

#define XTOS_SET_MIN_INTLEVEL(intlevel) \
    ({ \
        unsigned __tmp, __tmp2, __tmp3; \
        __asm__ __volatile__( \
            "rsr.ps %0\n" \
            "movi   %2, " __STRINGIFY(intlevel) "\n" \
            "extui  %1, %0, 0, 4\n" \
            "blt    %2, %1, 1f\n" \
            "rsil   %0, " __STRINGIFY(intlevel) "\n" \
            "1:\n" \
            : "=a" (__tmp), "=&a" (__tmp2), "=&a" (__tmp3) : : "memory" ); \
    __tmp;})

#define XTOS_RESTORE_INTLEVEL(restoreval) \
    do { \
        unsigned __tmp = (restoreval); \
        __asm__ __volatile__( \
            "wsr.ps  %0\n" \
            "rsync\n" \
            : : "a" (__tmp) : "memory" ); \
    } while(false)
```