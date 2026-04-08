All of the methods described are used to work with processes.
## Structures

### ExportSymbol

```c
typedef struct _ExportSymbol {
    PCHAR   name;      // symbol name
    DWORD   ordinal;   // export ordinal number
    DWORD   rva;       // relative virtual address
    uint64_t address;  // absolute memory address
} ExportSymbol, *PExportSymbol;
```

Represents an exported symbol (function or variable) from a module.

---

### JvmProccess

```c
typedef struct _JvmProccess {
    HANDLE      hProccess;   // handle to the target process
    PVOID       hJvmDll;     // base address of loaded JVM DLL
    JvmVersion  version;     // detected JVM version
} JvmProccess, *PJvmProccess;
```

Represents a target process running a Java Virtual Machine.

| Field       | Type         | Description |
|-------------|--------------|-------------|
| `hProccess` | `HANDLE`     | Handle to the opened process (note: typo preserved from original) |
| `hJvmDll`   | `PVOID`      | Base address of the loaded JVM DLL in the process |
| `version`   | `JvmVersion` | Version identifier of the detected JVM |

---

### JvmVersion

```c
typedef unsigned char JvmVersion;
```

Simple unsigned 8-bit integer representing the JVM version (e.g., 8 = Java 8, 11 = Java 11, 17 = Java 17, etc.).

## ApiFindFirstProcessByTitle

```c++
SJStatus ApiFindFirstProcessByTitle(
    Out_ PJvmProccess Proc,
    In_  PCHAR       ProcName,
    In_  PCHAR       FindTitle
);
```

**Parameters**

- `[out] Proc` (`JvmProccess*`) — pointer to a process that will be filled in if successful.
- `[in] ProcName` (`const char*`) — process name string, e.g., `javaw.exe`.
- `[in] FindTitle` (`const char*`) — example title string, e.g., `Minecraft`.

**Returns**

`SJStatus` (`short`) — success status. If the process is not found, the output pointer `Proc` will not be populated.

## ApiGetModuleAddress

```c++
SJStatus ApiGetModuleAddress(Out_ PVOID* Module, 
                            In_ HANDLE Process, 
                            In_ PCHAR ModuleName);
```

**Parameters**

- `[out] Module` (`void**`) — a pointer to the module address that will be filled with the base address.
- `[in] Process` (`HANDLE`) — handle the process that needs to search for the module.
- `[in] ModuleName` (`const char*`) — Module name, e.g., `jvm.dll`.

**Returns**

`SJStatus` (`short`) — success status. If the process is not found, the output pointer `Module` will not be populated.

## ApiNewJvmProcessByPid

```c++
SJStatus ApiNewJvmProcessByPid(Out_ PJvmProccess Proc, 
                               In_ DWORD PID);
```

**Parameters**

- `[out] Proc` (`JvmProccess*`) — A pointer to a process that will be filled as a result.
- `[in] PID` (`DWORD `) — pID Process.

**Returns**

`SJStatus` (`short`) — success status. If the process is not found, the output pointer `Proc` will not be populated.

## ApiGetJvmVersionFromModule

```c++
JvmVersion ApiGetJvmVersionFromModule(In_ HANDLE hProcess, 
                                      In_ PVOID hJvmDll);
```

**Parameters**

- `[in] hProcess` (`HANDLE`) — the required handle of the process
- `[in] hJvmDll` (`void*`) — pointer to the jvm.dll process module

**Returns**

`JvmVersion` (`unsigned char`) — the jvm version will return 0 if an error occurs.

## ApiGetExportSymbolsByProcess

```c++
SJStatus ApiGetExportSymbolsByProcess(Out_ ExportSymbolList* ExportSymbol, 
                                      In_ JvmProccess Proc);
```

**Parameters**

- `[out] ExportSymbol` (`ExportSymbolList`) — pointer to the export row table
- `[in] Proc` (`JvmProccess*`) — targer jvm process 

**Returns**

`SJStatus ` (`short`) — returns whether the export of the string was successful. If there are no strings in the process, it is an error: SJStatusNotFound (0x0005B)