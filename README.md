# learn-assembly
Assembly language changes a **lot** across platforms. The big idea is this:

**assembly is not one universal language**
It is tied to the **CPU architecture** and also partly to the **operating system** and **toolchain**.

Here are the main differences.

## 1. Different CPU architectures = different assembly languages

Each CPU family has its own instruction set.

Examples:

* **x86 / x86-64** → used on most desktop/laptop Intel and AMD CPUs
* **ARM / ARM64** → used on phones, Raspberry Pi, Apple Silicon, many embedded devices
* **MIPS** → used in some older embedded systems
* **RISC-V** → newer open architecture
* **PowerPC** → older Macs, game consoles, embedded

So a program written in **x86 assembly** will not run on **ARM** without rewriting it.

Example idea:

**x86**

```asm
mov eax, 5
add eax, 3
```

**ARM64**

```asm
mov w0, #5
add w0, w0, #3
```

Same purpose, different syntax and rules.

---

## 2. Instruction names and behavior differ

Different platforms may use different instructions for the same job.

For example:

* moving data
* adding numbers
* calling functions
* jumping to labels
* accessing memory

In x86 you may see:

```asm
mov eax, ebx
```

In ARM:

```asm
mov w0, w1
```

Even when instruction names look similar, the exact behavior can differ.

---

## 3. Registers are different

Each architecture has different registers.

### x86-32

* `eax`, `ebx`, `ecx`, `edx`, `esi`, `edi`, `esp`, `ebp`

### x86-64

* `rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`, `rsp`, `rbp`
* also `r8` to `r15`

### ARM64

* `x0` to `x30`
* 32-bit versions are `w0` to `w30`

So even storing a simple value looks different on each platform.

---

## 4. Syntax style differs even on the same CPU

This part confuses beginners a lot.

On **x86**, there are at least two popular syntax styles:

### Intel syntax

```asm
mov eax, 1
add eax, 2
```

### AT&T syntax

```asm
movl $1, %eax
addl $2, %eax
```

Differences:

* register names have `%`
* immediate values have `$`
* operand order is often reversed
* instruction suffixes like `b`, `w`, `l`, `q`

So even on the **same CPU**, assembly can look very different.

---

## 5. Function calling conventions differ

Platforms differ in **how functions receive arguments** and **return values**.

This is called the **calling convention**.

For example on **x86-64**:

### Linux/macOS (System V ABI)

* first args usually in: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`

### Windows x64

* first args usually in: `rcx`, `rdx`, `r8`, `r9`

So the same function written for Linux x86-64 may need changes for Windows x86-64.

---

## 6. System calls differ by operating system

Even on the same CPU, operating systems provide services differently.

Things like:

* printing text
* opening files
* exiting a program

are handled differently on Linux, Windows, and macOS.

### Linux x86-64 syscall example

```asm
mov rax, 60
mov rdi, 0
syscall
```

This exits a program.

On Windows, you usually do not use Linux-style syscalls like that. You usually call Windows API functions instead.

So:

* **same CPU**
* **different OS**
* **different assembly code**

---

## 7. Object file formats differ

The output format used by assembler/linker also depends on platform.

Examples:

* **ELF** → Linux
* **PE** → Windows
* **Mach-O** → macOS

This affects:

* how binaries are linked
* symbol naming
* sections
* debugging info

So platform differences are not only CPU instructions, but also executable format.

---

## 8. Memory addressing styles differ

Different architectures handle memory differently.

### x86

Allows pretty complex memory operands:

```asm
mov eax, [ebx+ecx*4+8]
```

### Some RISC architectures

Usually use simpler load/store style:

```asm
ldr w0, [x1, #8]
```

RISC machines often require more separate instructions.

---

## 9. Endianness may differ

Some platforms store bytes in different order.

* **little-endian**: least significant byte first
* **big-endian**: most significant byte first

This matters when:

* reading binary files
* networking
* reverse engineering
* embedded work

x86 is little-endian.
ARM is usually little-endian today, but architecture support can vary.

---

## 10. Available instruction features differ

Some CPUs have special instruction sets:

* SSE
* AVX
* NEON
* FPU instructions
* vector instructions

So optimized assembly for one CPU may not work on another.

Example:

* x86 uses **SSE/AVX**
* ARM uses **NEON**

---

# In one sentence

Assembly differs across platforms in:

* **instruction set**
* **registers**
* **syntax**
* **calling convention**
* **system calls**
* **binary format**
* **toolchain**
* **OS interface**

---

# Simple way to think about it

You can split “platform difference” into 3 layers:

### 1. CPU architecture

What instructions exist?
Example: x86 vs ARM

### 2. OS / ABI

How do functions, syscalls, executables work?
Example: Linux vs Windows

### 3. Assembler syntax/tool

How do you write it?
Example: NASM Intel syntax vs GAS AT&T syntax

---

# Example of “same idea, different platform”

Goal: return number 5 from a function.

### x86-64

```asm
mov eax, 5
ret
```

### ARM64

```asm
mov w0, #5
ret
```

Same logic, different registers and syntax.

---

# Best beginner advice

Start with **one platform only** first.

Good beginner choices:

* **x86-64 + Linux + NASM**
  or
* **ARM64 + Linux**

Do not try to learn “assembly in general” at once, because that gets messy fast.

A better mindset is:

> “I am learning x86-64 assembly for Linux using NASM”

That is specific and practical.

If you want, next I can make you a **side-by-side comparison table of x86, x86-64, ARM, and ARM64 assembly**.
Yep — here’s a clean side-by-side comparison.

## x86 vs x86-64 vs ARM vs ARM64

| Feature                | x86 (32-bit)                                           | x86-64 (64-bit)                                                  | ARM (32-bit)                                        | ARM64 / AArch64                             |
| ---------------------- | ------------------------------------------------------ | ---------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------- |
| Bit size               | 32-bit                                                 | 64-bit                                                           | 32-bit                                              | 64-bit                                      |
| Common use             | Older PCs, legacy software                             | Modern desktops/laptops/servers                                  | Older phones, embedded                              | Modern phones, Apple Silicon, ARM servers   |
| Main register names    | `eax`, `ebx`, `ecx`, `edx`, `esi`, `edi`, `esp`, `ebp` | `rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`, `rsp`, `rbp`, `r8-r15` | `r0-r15`                                            | `x0-x30`                                    |
| Smaller register views | `ax`, `al`, `ah` etc.                                  | `eax`, `ax`, `al` etc.                                           | mostly same register used with instruction behavior | `w0-w30` are lower 32-bit parts of `x0-x30` |
| Stack pointer          | `esp`                                                  | `rsp`                                                            | `sp` / usually `r13`                                | `sp`                                        |
| Frame/base pointer     | `ebp`                                                  | `rbp`                                                            | often `r11` or `fp` depending on ABI                | `x29` often used as frame pointer           |
| Return value register  | usually `eax`                                          | usually `rax`                                                    | usually `r0`                                        | usually `x0`                                |
| Instruction style      | CISC                                                   | CISC                                                             | RISC                                                | RISC                                        |
| Memory model           | Can operate directly on memory a lot                   | Can operate directly on memory a lot                             | Mostly load/store                                   | Strict load/store style                     |
| Example move           | `mov eax, ebx`                                         | `mov rax, rbx`                                                   | `mov r0, r1`                                        | `mov x0, x1`                                |
| Example add            | `add eax, ebx`                                         | `add rax, rbx`                                                   | `add r0, r0, r1`                                    | `add x0, x0, x1`                            |
| Immediate syntax       | `mov eax, 5`                                           | `mov rax, 5`                                                     | `mov r0, #5`                                        | `mov x0, #5`                                |
| Memory access example  | `mov eax, [ebx]`                                       | `mov rax, [rbx]`                                                 | `ldr r0, [r1]`                                      | `ldr x0, [x1]`                              |
| Store example          | `mov [ebx], eax`                                       | `mov [rbx], rax`                                                 | `str r0, [r1]`                                      | `str x0, [x1]`                              |
| Function arguments     | often stack-based in old conventions                   | mostly registers in modern ABIs                                  | usually `r0-r3` first                               | usually `x0-x7` first                       |
| Instruction length     | Variable                                               | Variable                                                         | Mostly fixed                                        | Fixed                                       |
| Endianness             | Little-endian                                          | Little-endian                                                    | Usually little-endian today                         | Usually little-endian                       |
| Popular OSes           | Old Windows/Linux                                      | Windows/Linux/macOS                                              | Embedded Linux, older Android                       | Android, Linux, macOS on Apple Silicon      |
| Common assemblers      | NASM, MASM, GAS                                        | NASM, MASM, GAS                                                  | GAS, ARM assembler                                  | GAS, LLVM assembler                         |

---

## Same operation across all four

### 1. Put number 5 into a register

| x86          | x86-64       | ARM          | ARM64        |
| ------------ | ------------ | ------------ | ------------ |
| `mov eax, 5` | `mov rax, 5` | `mov r0, #5` | `mov x0, #5` |

---

### 2. Add two values

Let’s say: result = a + b

| x86            | x86-64         | ARM              | ARM64            |
| -------------- | -------------- | ---------------- | ---------------- |
| `add eax, ebx` | `add rax, rbx` | `add r0, r0, r1` | `add x0, x0, x1` |

Notice the cool difference:

* **x86/x86-64** often use 2-operand style
  destination is also one input
* **ARM/ARM64** usually use 3-operand style
  `add dest, src1, src2`

That’s one of the biggest visual differences.

---

### 3. Load from memory

Load value from address stored in another register.

| x86              | x86-64           | ARM            | ARM64          |
| ---------------- | ---------------- | -------------- | -------------- |
| `mov eax, [ebx]` | `mov rax, [rbx]` | `ldr r0, [r1]` | `ldr x0, [x1]` |

x86 uses `mov` for many things.
ARM splits memory load/store more clearly into `ldr` and `str`.

---

### 4. Store to memory

| x86              | x86-64           | ARM            | ARM64          |
| ---------------- | ---------------- | -------------- | -------------- |
| `mov [ebx], eax` | `mov [rbx], rax` | `str r0, [r1]` | `str x0, [x1]` |

---

### 5. Return from function

| x86   | x86-64 | ARM     | ARM64 |
| ----- | ------ | ------- | ----- |
| `ret` | `ret`  | `bx lr` | `ret` |

Important:

* In **ARM 32-bit**, returning often uses `bx lr`
* In **ARM64**, there is a direct `ret`

---

## Register comparison

### x86 (32-bit)

```asm
eax ebx ecx edx esi edi esp ebp
```

### x86-64

```asm
rax rbx rcx rdx rsi rdi rsp rbp r8 r9 r10 r11 r12 r13 r14 r15
```

### ARM (32-bit)

```asm
r0-r15
```

Special meaning often:

* `r13` = stack pointer
* `r14` = link register
* `r15` = program counter

### ARM64

```asm
x0-x30
```

Special meaning often:

* `sp` = stack pointer
* `x29` = frame pointer
* `x30` = link register

And:

```asm
w0-w30
```

are the 32-bit views of those registers.

---

## Calling convention quick view

| Platform               | First arguments                        | Return value |
| ---------------------- | -------------------------------------- | ------------ |
| x86 (common old cdecl) | stack                                  | `eax`        |
| x86-64 Linux/macOS     | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` | `rax`        |
| x86-64 Windows         | `rcx`, `rdx`, `r8`, `r9`               | `rax`        |
| ARM 32-bit             | `r0-r3`                                | `r0`         |
| ARM64                  | `x0-x7`                                | `x0`         |

This part matters a ton when calling C functions.

---

## Syntax personality of each one

### x86 / x86-64

Feels dense and flexible.

Example:

```asm
mov eax, [ebx+ecx*4+8]
```

Very compact. Very powerful. Also very easy to stare at like it insulted your family.

### ARM / ARM64

Feels cleaner and more regular.

Example:

```asm
ldr x0, [x1, #8]
```

Usually easier to read once you get used to it.

---

## Tiny function comparison

Function:

```c
int add(int a, int b) {
    return a + b;
}
```

### x86 (concept idea)

```asm
; arguments often on stack
mov eax, [esp+4]
add eax, [esp+8]
ret
```

### x86-64 Linux

```asm
; a in edi, b in esi
mov eax, edi
add eax, esi
ret
```

### ARM 32-bit

```asm
; a in r0, b in r1
add r0, r0, r1
bx lr
```

### ARM64

```asm
; a in w0, b in w1
add w0, w0, w1
ret
```

This example shows how modern architectures love passing arguments in registers.

---

## Biggest practical differences

### x86

* older 32-bit desktop style
* many old tutorials use this
* lots of legacy knowledge

### x86-64

* best for learning on most PCs
* modern desktop/server assembly
* more registers, better calling conventions

### ARM

* common in older embedded/mobile
* uses load/store design
* `bx lr` and link register stuff is important

### ARM64

* modern ARM
* cleaner than ARM32
* super relevant today because of phones + Apple Silicon

---

## Best beginner pick

For you, I’d say:

* **x86-64** if you are on a normal Intel/AMD Linux machine
* **ARM64** if you want modern mobile / Apple Silicon / newer ARM direction

If you want the **easiest path with lots of tutorials**, go with:

**x86-64 + Linux + NASM**

If you want, next I can make you a **one cheat sheet image/table for common instructions across these four architectures**.
