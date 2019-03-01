# Things I Don't Completely Understand.
This is going to be a collection of topics and hints at possible answers that I cannot find authoritative answers to. Hints come from various sources such as issues postings, discussions etc.
## The correct situations to use: delay(0), delay(1), yield(), and optimistic_yield().
delay() and yield() are basically understood; however, there appear to be some finer details to be understood. I cannot find any formal description of optimistic_yield() and its use.

[Develo - devyte posted:](https://github.com/esp8266/Arduino/issues/1255#issuecomment-443467524)
>Note: if the code here must yield, the correct way is with a delay(0) as originally proposed. That will yield when in CONT, and do nothing when in SYS. In contrast, optimistic_yield() only skips yield when called too soon after loop() entry.

## Need a better understanding of references to CONT vs. SYS

`delayMicroseconds(1000)` is not interchangeable with `delay(1)`. `delayMicroseconds()` does not call `yield()`; `delay()` will call `yield()`.[1](https://github.com/esp8266/Arduino/issues/2240)

## No question Not Multithreaded
[A Comment](https://github.com/esp8266/Arduino/issues/1870#issuecomment-334351103)