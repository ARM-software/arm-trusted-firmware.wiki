The following sections contain TF coding guidelines. They are continually evolving and should not be considered "set in stone". Feel free to question them and provide feedback. Some of the guidelines may also apply to other codebases.

**Note: The existing TF codebase does not necessarily comply with all the below guidelines but the intent is for it to do so eventually.**

## Linux coding style

Trusted Firmware re-uses the [Linux Coding Style](https://www.kernel.org/doc/Documentation/CodingStyle). This is enforced by the checkpatch tool, which can be found in the Linux source code (for example, [here](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/scripts/checkpatch.pl
) in Linus's tree).

For convenience, the top-level TF makefile has a `checkpatch` target, which defines a set of checkpatch options used in TF. Checkpatch errors will gate upstream merging of pull requests. Checkpatch warnings will not gate merging but should be reviewed and fixed if possible. Some checkpatch warnings in the TF codebase are deliberately ignored. These include:

*   **WARNING: line over 80 characters** : Although the codebase should generally conform to the 80 char limit, this is overly restrictive in some cases.

*   **WARNING: do not add new typedefs** : The TF maintainers consider this an over restriction. However, we do have some additional guidelines on the use of typedefs (see [below](#avoid-anonymous-typedefs-of-structsenums-in-header-files)).

*   **WARNING: Use of volatile is usually wrong: see [Documentation/volatile-considered-harmful.txt](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/volatile-considered-harmful.txt)** : Although this document contains some very useful information, there are several legimate uses of the volatile keyword within the TF codebase.


## Use of built-in "C" and stdlib data types
Although TF currently only supports AArch64 platforms, it is desirable for the codebase to be as portable as possible, especially for AArch32. To help with this, the following data type usage guidelines should be followed:

*   Where possible, use the built-in "C" data types for variable storage (for example, `char`, `int`, `long long`, ...) instead of the standard "C99" types. Most code is typically only concerned about the minimum size of the data stored, which the built-in "C" types guarantee.
*   Avoid using the exact-size standard "C99" types in general (for example, `uint16_t`, `uint32_t`, `uint64_t`, ...) since they can prevent the compiler from making optimizations. There are legitimate uses for them, for example to represent data of a known structure. When using them in struct definitions, consider how padding in the struct will work across architectures. For example, extra padding may be introduced in AArch32 systems if a struct member crosses a 32-bit boundary.
*   Use `int` as the default integer type - it's likely to be the fastest on all systems. Also this can be assumed to be 32-bit, as a consequence of the Procedure Call Standard for the ARM Architecture.
*   Avoid use of `short` as this may end up being slower than `int` in some systems. If you need the variable to be exactly 16-bit, use `int16_t` or `uint16_t`.
*   Avoid use of `long`. This is guaranteed to be at least 32-bit but given that `int` is 32-bit on ARM platforms, there is no use for it. For integers at least 64-bit, use `long long`.
*   Use `char` for storing text. Use `uint8_t` for storing other 8-bit data.
*   Avoid unsigned integers for ordinary variables (for example, counts, indices, sizes, ...). C implicitly converts signed and unsigned integers between each other, which can lead to unexpected results when comparing signed and unsigned integers. It's usually better to use signed integers combined with assertions to ensure correctness. However, there are legitimage uses for unsigned integers, for example:
    *   When the extra bit of range is important (for example, a bitmask that uses bits 0-31).
    *   To store data of a non-specific type (for example, buffers or register contents). This kind of data may later need converting to a more specific type, and in general it's safer to convert from an unsigned type to a signed type than the other way around, to avoid potential sign extension problems.
*   For pointer types:
    *   If an argument in a function declaration is pointing to a known type, then simply use a pointer to that type (for example, `struct my_struct *`).
    *   If a variable, including an argument in a function declaration, is pointing to a general memory mapped address, an array of pointers or other structure likely to require pointer arithmetic, use `uintptr_t`. This will reduce the amount of casting required in the code. Avoid using `unsigned long` or `unsigned long long` for this purpose; it may work but is less portable.
    *   For other pointer arguments in a function declaration, use `void *`. This includes pointers to types that are abstracted away from the known API and pointers to arbitrary data. This allows the calling function to pass a pointer argument to the function without any explicit casting (the cast to `void *` is implicit). The function implementation can then do the appropriate casting to a specific type.
    *   Use `ptrdiff_t` to compare the difference between 2 pointers.
*   Use `size_t` when storing `sizeof()` something.
*   (Rarely) use `ssize_t` when returning `sizeof()` or error from a function.
*   Use `u_register_t` when it's important to store the contents of a register in its native size (32-bit in AArch32 and 64-bit in AArch64). This is not a standard "C99" type but is widely available in stdlib implementations, including the FreeBSD version included in the TF codebase. Where possible, cast the variable to a more appropriate type before interpreting the data.
    For example, the following struct in `bl_common.h` could use this type to minimize the storage required for the set of registers:

    ```
    typedef struct aapcs64_params {
        u_register_t arg0;
        u_register_t arg1;
        u_register_t arg2;
        u_register_t arg3;
        u_register_t arg4;
        u_register_t arg5;
        u_register_t arg6;
        u_register_t arg7;
    } aapcs64_params_t;
    ```
    If some code wants to operate on `arg0` and knows that it represents a 32-bit unsigned integer on all systems, cast it to `unsigned int`.
*   Avoid using the other stdlib types (e.g. in `stdint.h`, `types.h`, etc...) unless agreed with the TF maintainers.

These guidelines should be updated if additional types are needed.

## Avoid printf and use logging macros
The stdlib function `printf` is available in TF but it consumes a lot of stack space. RAM is usually a critical resource in TF code so the function `tf_printf` is also provided in `debug.h`. This contains a subset of `printf` functionality and uses much less stack.

`debug.h` also provides logging macros (for example `WARN` and `ERROR`), which wrap `tf_printf` but allow the entire line to be compiled out depending on the `make` command. Use these macros to avoid print statements being compiled unconditionally into the binary.

Each logging macro has a numerical log level:

```
#define LOG_LEVEL_NONE			0
#define LOG_LEVEL_ERROR			10
#define LOG_LEVEL_NOTICE		20
#define LOG_LEVEL_WARNING		30
#define LOG_LEVEL_INFO			40
#define LOG_LEVEL_VERBOSE		50
```

By default, all logging statements with a log level `<= LOG_LEVEL_INFO` will be compiled into debug builds, and all statements with a log level `<= LOG_LEVEL_NOTICE` will be compiled into release builds. This can be overridden from the command line or by the platform make file (although it may be necessary to clean the build directory first). For example, to enable `VERBOSE` logging on FVP:

```
make PLAT=fvp LOG_LEVEL=50 all
```

## Error handling
### Using CASSERT to check for compile time data errors
Where possible, use the `CASSERT` macro to check the validity of data known at compile time instead of checking validity at runtime, to avoid unnecessary runtime code.

For example, this can be used to check that the assembler's and compiler's views of the size of an array is the same.

```
#include <cassert.h>

#define MY_STRUCT_SIZE 8 /* Used by assembler source files */

struct my_struct {
        uint32_t arg1;
        uint32_t arg2;
};

CASSERT(MY_STRUCT_SIZE == sizeof(struct my_struct), assert_my_struct_size_mismatch);
```

If `MY_STRUCT_SIZE` in the above example were wrong then the compiler would emit an error like this:

```
my_struct.h:10:1: error: size of array ‘assert_my_struct_size_mismatch’ is negative
```

### Using assert() to check for programming errors
In general, each secure world TF image (BL1, BL2, BL31 and BL32) should be treated as a tightly integrated package; the image builder should be aware of and responsible for all functionality within the image, even if code within that image is provided by multiple entities. This allows us to be more aggressive in interpreting invalid state or bad function arguments as programming errors using `assert()`, including arguments passed across platform porting interfaces. This is in contrast to code in a Linux environment, which is less tightly integrated and may attempt to be more defensive by passing the error back up the call stack. 

Where possible, badly written TF code should fail early using `assert()`. This helps reduce the amount of untested conditional code. These statements are not compiled into release builds. 

Examples:
*   Bad argument supplied to library function.
*   Bad argument provided by platform porting function.
*   Internal secure world image state is inconsistent.

### Handling integration errors
Each secure world image may be provided by a different entity (for example, a Trusted Boot vendor may provide BL2, a TEE vendor may provide BL32 and the OEM/SoC vendor may provide the other images). An image may contain bugs that are only visible when the images are integrated together. The system integrator may not even have access to the debug variants of all the images in order to check if asserts are firing; for example, the release variant of BL1 may have already been burnt into the SoC. Therefore, TF code that detects an integration error should _not_ consider this a programming error, and should always take action, even in release builds. If the integration error is considered non-critical, it should be treated as a recoverable error; if the error is considered critical, it should be treated as an unexpected unrecoverable error (see following sections).

### Handling recoverable errors
The secure world must not crash when supplied with bad data from an external source, for example data from the normal world or a hardware device. Similarly, the secure world must not crash if it detects a non-critical problem within itself or the system. It must make every effort to recover from the problem, by emitting a `WARN` message, performing any necessary error handling and continuing.

Examples:
*   Secure world receives SMC from normal world with bad arguments.
*   Secure world receives SMC from normal world at unexpected time.
*   BL31 receives SMC from BL32 with bad arguments.
*   BL31 receives SMC from BL32 at unexpected time.
*   Secure world receives recoverable error from hardware device. Retrying the operation may help here.
*   Non-critical secure world service is not functioning correctly.
*   BL31 SPD discovers minor configuration problem with corresponding SP. 

### Handling unrecoverable errors
In some cases it may not be possible for the secure world to recover from an error. This situation should be handled in one of the following ways:

1.  If the unrecoverable error is unexpected, then emit an `ERROR` message and `panic()`. This will end up calling the platform specific function `plat_panic_handler()`.
2.  If the unrecoverable error is expected to occur in certain circumstances, then emit an `ERROR` message and call the platform specific function `plat_error_handler()`.

Cases 1 and 2 are subtly different. A platform may implement `plat_panic_handler` and `plat_error_handler` in the same way (for example, by waiting for a secure watchdog to timeout or invoking an interface on the platform's power controller to reset the platform). However, `plat_error_handler` may take additional action for some errors (for example, it may set a flag so the platform resets into a different mode). Also, `plat_panic_handler()` may implement additional debug functionality (for example, invoking a hardware breakpoint).

Examples of unexpected unrecoverable errors:
*   BL32 receives unexpected SMC response from BL31 that it's unable to recover from.
*   BL31 Trusted OS SPD code discovers that BL2 has not loaded the corresponding Trusted OS, which is critical for platform operation.
*   Secure world discovers that a critical hardware device is an unexpected and unrecoverable state.
*   Secure world receives unexpected and unrecoverable error from a critical hardware device.
*   Secure world discovers that it's running on unsupported hardware.

Examples of expected unrecoverable errors:
*   BL1/BL2 fails to load next image due to missing/corrupt firmware on disk.
*   BL1/BL2 fails to authenticate next image due to invalid certificate.
*   Secure world continuously receives recoverable errors from hardware device but is unable to proceed without a valid response.

### Handling critical unresponsiveness
If the secure world is waiting for a response from an external source (for example, the normal world or a hardware device), which is critical for continued operation, it must not wait indefinitely. It must have a mechanism (for example, a secure watchdog) for resetting itself and/or the external source to prevent the system from executing in this state indefinitely.

Examples:
*   BL1 is waiting for the normal world to raise an SMC to proceed to the next stage of the secure firmware update process.
*   A Trusted OS is waiting for a response from a proxy in the normal world, which is critical for continued operation.
*   Secure world is waiting for a hw response, which is critical for continued operation.

## Security considerations
[Under construction]

Part of the security of a platform is handling errors correctly, as described in the previous section. There are other security considerations, which are described in this section.

### Do not leak secrets to the normal world
The secure world must not leak secrets to the normal world, for example in response to an SMC.

### Handling Denial of Service attacks
The secure world should never crash or become unusable due to receiving too many normal world requests (a Denial of Service or DoS attack). It should have a mechanism for throttling or ignoring normal world requests.

## Library and driver code
TF library code (under `lib/` and `include/lib`) is simply any code that provides a reusable interface to other code, potentially even to code outside of TF.

In some systems, drivers must conform to a specific driver framework to provide services to the rest of the system. TF has no driver framework and the distinction between a driver and library is somewhat subjective. We define a driver (under `drivers/` and `include/drivers/`) as code that interfaces with hardware via a memory mapped interface. Some drivers (for example, the ARM CCI driver in `include/drivers/arm/cci.h`) provide a general purpose API to that specific hardware. Other drivers (for example, the ARM PL011 console driver in `drivers/arm/pl011/pl011_console.S`) provide a specific hardware implementation of a more abstract library API. In the latter case there potentially may be multiple drivers for the same hardware device.

Neither libraries nor drivers should depend on platform specific code. If they require platform specific data (for example, a base address) to operate, they should provide an initialization function that takes the platform specific data as arguments).

TF common code (under `common/` and `include/common/`) is code that is re-used by other generic (non-platform-specific) TF code. It is effectively internal library code.

## #include statements
Any header files under `include/` are "system" includes and should be included using the `#include <file.h>` syntax. For new system includes directories, it may be necessary to add the directory to the existing list by adding a line like this to the platform makefile:

```
PLAT_INCLUDES		+=	-Iinclude/plat/myplat
```

Header files that are included from the same or relative directory as the source file are "user" includes and should be included using the `#include "relative-path/file.h"` syntax. It is also possible to add user include directories by adding a line like this to the platform makefile:

```
PLAT_INCLUDES		+=	-iquoteplat/myplat/myinclude
```

`#include` statements should be in alphabetical order, with "system" includes listed before "user" includes.

Where possible, it is better to minimize `#include` statements in header files to avoid deep header nesting. Use forward declarations if the header doesn't actually make use of a struct/enum. The following guideline helps enable this.

## Avoid anonymous typedefs of structs/enums in header files

For example, the following definition...

```
typedef struct {
        int arg1;
        int arg2;
} my_struct_t;
```

...is better written as...

```
typedef struct my_struct {
        int arg1;
        int arg2;
} my_struct_t;
```

This allows function declarations in other header files that depend on the struct/enum to forward declare the struct/enum instead of including the entire header.

So, ...

```
#include <my_struct.h>

void my_func(my_struct_t *arg);
```

...can instead be written as...

```
struct my_struct;

void my_func(struct my_struct *arg);
```

## Use const data where possible

For example, the following code...

```
struct my_struct {
        int arg1;
        int arg2;
};

void init(struct my_struct *ptr);

void main(void)
{
        struct my_struct x;
        x.arg1 = 1;
        x.arg2 = 2;
        init(&x);
}
```

... is better written as ...

```
struct my_struct {
        int arg1;
        int arg2;
};

void init(const struct my_struct *ptr);

void main(void)
{
        const struct my_struct x = { 1, 2 };
        init(&x);
}
```

This allows the linker to put the data in a read-only data section instead of a writeable data section, which may result in a smaller and faster binary. Note that this may require dependent functions (`init()` in the above example) to have `const` arguments, assuming they don't need to modify the data.

## Commit message format
[Placeholder]

## Year in copyright statements
All files in the TF codebase start with a line like this:

`Copyright (c) 2013-2016, ARM Limited and Contributors. All rights reserved.`

If a file is touched and the end year is no longer correct, it should be modified to reflect the current year. This is not strictly enforced and it is not necessary to update files solely to correct the year.
