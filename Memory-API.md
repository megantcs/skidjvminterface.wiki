## ApiSetTargetHandle

```c
VOID ApiSetTargetHandle(HANDLE Proc);
```

Sets the target process for subsequent memory read/write operations.

**Parameters**

- `[in] Proc` (`HANDLE`) — handle to the target process.

**Remarks**

All memory read/write methods are stateful — they operate on the currently set target process. This method must be called before using `ApiWritemem` or `ApiReadmem`. If no target handle is set, those methods will return:

```
SJInvalidState (0x000CB)
```

---

## Process Memory Operations

```c
SJStatus ApiWritemem(PVOID Buffer, PVOID Address, size_t Size);
SJStatus ApiReadmem(PVOID Buffer, PVOID Address, size_t Size);
```

Writes or reads a block of memory from the currently set target process.

**Parameters** (both functions)

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `[in] Buffer`  | `PVOID`   | Pointer to local buffer containing data to write (for `ApiWritemem`) or receiving data read (for `ApiReadmem`). |
| `[in] Address` | `PVOID`   | Target address in the remote process. |
| `[in] Size`    | `size_t`  | Number of bytes to read or write. |

**Return Value**

`SJStatus` — success status. Returns `SJInvalidState` (0x000CB) if no target process has been set via `ApiSetTargetHandle`.

---

### Example

```c
HANDLE hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
ApiSetTargetHandle(hProcess);

int localValue = 42;
SJStatus status = ApiWritemem(&localValue, (PVOID)0x12345678, sizeof(localValue));

int readValue = 0;
status = ApiReadmem(&readValue, (PVOID)0x12345678, sizeof(readValue));
```