# Module 1 - The Core Problem

Any code you ever run has to eventually be run by the CPU.

That's the actual piece of hardware doing the work. It fetches each instruction from memory, decodes it, and executes it. One at a time. In a loop.

And that CPU only "understands" a limited set of instructions.


The CPU doesn't know Kotlin. It doesn't know Java. It doesn't know C. It only understands binary instructions that match its instruction set.

So every time you write a line of code, something has to bridge that gap. That something is what this series is about.

## The instruction set

Every CPU architecture out there exposes a limited, finite set of instructions that it "understands".

The two that dominate the market are ARM and x86. Your Android phone almost certainly runs on ARM. Your dev machine is likely x86 (or ARM if you're on Apple silicon).

Here are their official instruction set references - not required reading, just useful to have a feel for the actual scale:

- [ARM Architecture Reference Manual](https://developer.arm.com/documentation/ddi0487/latest)
- [x86 Instruction Set Reference](https://www.felixcloutier.com/x86/)

What's interesting is that despite looking different, all instruction set architectures largely fall into the same major categories. And all the code we write - regardless of language, platform, or framework - boils down to these instructions in the end, depending on the CPU it's running on.

```
┌─────────────────────────────────────────────────────────┐
│         THE 5 CATEGORIES OF ALL INSTRUCTION SETS        │
├─────────────────┬───────────────────────────────────────┤
│ 1. ARITHMETIC   │ ADD, SUB, MUL, DIV                    │
│                 │ → do math on numbers                  │
├─────────────────┼───────────────────────────────────────┤
│ 2. LOGIC        │ AND, OR, NOT, XOR                     │
│                 │ → operate on bits directly            │
├─────────────────┼───────────────────────────────────────┤
│ 3. DATA MOVE    │ MOV, LDR, STR, PUSH, POP              │
│                 │ → move data between memory/registers  │
├─────────────────┼───────────────────────────────────────┤
│ 4. COMPARISON   │ CMP, TEST                             │
│                 │ → compare two values, set flags       │
├─────────────────┼───────────────────────────────────────┤
│ 5. CONTROL FLOW │ JMP, CALL, RET, branch instructions   │
│                 │ → decide what instruction runs next   │
└─────────────────┴───────────────────────────────────────┘
```

## Seeing it yourself

We're taking the simplest possible example - adding two numbers. Here's the source code in C.

```c
int add(int a, int b) {
    return a + b;
}

int main() {
    return add(1, 2);
}
```

Run this to compile it down to assembly:

```bash
gcc -S -O1 main.c
```

This outputs a `main.s` file - the assembly equivalent of your C code.

```asm
        .file   "main.c"
        .text
        .globl  add
        .type   add, @function
add:
.LFB0:
        .cfi_startproc
        endbr64
        leal    (%rdi,%rsi), %eax
        ret
        .cfi_endproc
.LFE0:
        .size   add, .-add
        .globl  main
        .type   main, @function
main:
.LFB1:
        .cfi_startproc
        endbr64
        movl    $3, %eax
        ret
        .cfi_endproc
.LFE1:
        .size   main, .-main
        .ident  "GCC: (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0"
```

Looks like another world. And it is.

That was the assembly source - still somewhat human readable. Run `objdump -d a.out` on the compiled binary and you get the hex bytes the CPU directly loads and executes. 

Full output: [assembly](assembly-output.md) · [objdump](objdump-output.md).

And this definitely is a whole another world altogether. And the whole instructions change when switching the architecture.

At some point programmers decided this was too close to the metal. Writing architecture-specific instructions by hand doesn't scale. So we built languages where you just write `add(a, b)` - and something else figures out the exact instructions for the architecture you're targeting.

No matter what language you write in, which frameworks you use, barebones C or the latest trending tech stack - it all goes through different transformation processes but ends up as the same set of instructions the CPU knows. The abstraction changes. The bottom doesn't.

That's what the next module is about. What is that something - and how does it actually work.
