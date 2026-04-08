# skidjvminterface Library

A library for working with the JVM externally. This document describes all available functions and types.

---

## Basic Types

```c
typedef unsigned char JvmVersion;   // JVM version identifier (e.g., 8, 11, 17)
typedef short        SJStatus;      // Status code returned by most functions
```

---

## JNI Types

```c
// Primitive JNI types
typedef unsigned char  jboolean;    // unsigned 8-bit: 0 = false, 1 = true
typedef unsigned char  jbyte;       // signed 8-bit (stored as unsigned)
typedef unsigned short jchar;       // UTF-16 character (16-bit)
typedef short          jshort;      // signed 16-bit integer
typedef int            jint;        // signed 32-bit integer
typedef long           jlong;       // signed 64-bit integer
typedef float          jfloat;      // 32-bit IEEE 754 float
typedef double         jdouble;     // 64-bit IEEE 754 double

// JNI reference types
typedef unsigned short jfieldID;    // field identifier
typedef void*          jclass;      // class reference
typedef void*          jobject;     // object reference
typedef void*          jmethodID;   // method identifier
```

---

## Parameter Direction Macros

These macros indicate parameter direction and are purely documentation — they have no runtime effect.

```c
#define In_   // Input parameter — will not be modified
#define Out_  // Output parameter — pointer will be filled on success
```

| Macro   | Direction | Description |
|---------|-----------|-------------|
| `In_`   | Input     | Read-only parameter. Even if a pointer, its target won't be modified. |
| `Out_`  | Output    | Pointer that will be populated with data if the function succeeds. |

---

## Status Codes

```c
#define SJSuccess                  1       // Operation completed successfully
#define SJUnhandledError        0x0001B   // Unhandled error (e.g., exception occurred)
#define SJInvalidState          0x000CB   // Invalid state — no pointers set or invalid data
#define SJInvalidInParamaters   0x0002B   // Invalid input parameters
#define SJInvalidOutParamaters  0x0003B   // Invalid output parameters
#define SJErrorOpenProces       0x0004B   // Failed to open process
#define SJStatusNotFound        0x0005B   | Requested item not found
#define SJErrorEnumProcessModules 0x0006B // Failed to enumerate process modules
```

| Status Code | Value    | Description |
|-------------|----------|-------------|
| `SJSuccess` | `1`      | Success |
| `SJUnhandledError` | `0x0001B` | Unhandled error (e.g., exception) |
| `SJInvalidState` | `0x000CB` | Invalid state — no pointers set or invalid data |
| `SJInvalidInParamaters` | `0x0002B` | Invalid input parameters |
| `SJInvalidOutParamaters` | `0x0003B` | Invalid output parameters |
| `SJErrorOpenProces` | `0x0004B` | Failed to open process |
| `SJStatusNotFound` | `0x0005B` | Requested item not found |
| `SJErrorEnumProcessModules` | `0x0006B` | Failed to enumerate process modules |

---

## Quick Reference

```c
// Status check pattern
SJStatus status = SomeFunction(...);
if (status == SJSuccess) {
    // Success
}
```
