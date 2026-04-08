## HotspotContext

```c
typedef struct _HotspotContext {
    VMStructEntryList VMStructs;
    PJvmProccess      Proc;
} HotspotContext, *PHotspotContext;
```

**Description**

Context structure holding HotSpot VM introspection data.

**Fields**

| Field       | Type              | Description                          |
|-------------|-------------------|--------------------------------------|
| `VMStructs` | `VMStructEntryList` | List of VM structure entries for type introspection |
| `Proc`      | `PJvmProccess`    | Pointer to the target JVM process    |

---

## IJVMINTERFACE — JVM Interface Mirror

```c
typedef struct _IJVMINTERFACE {
    // --- Class & Field Lookup ---
    jclass     (*findClass)(PCHAR);
    jfieldID   (*findField)(jclass clazz, PCHAR fieldName, PCHAR signature);
    jint       (*getArrayLen)(jobject oop);
    jclass     (*getObjectClass)(jobject obj);
    jclass     (*getSuperclass)(jclass clazz);
    jboolean   (*isAssignableFrom)(jclass sub, jclass super);
    jboolean   (*isInstanceOf)(jobject obj, jclass clazz);
    jboolean   (*isSameObject)(jobject obj1, jobject obj2);

    // --- Object Allocation ---
    jobject    (*allocObject)(jclass clazz);

    // --- Instance Field Getters ---
    jobject    (*getFieldObject)(jobject obj, jfieldID fieldID);
    jint       (*getFieldInt)(jobject obj, jfieldID fieldID);
    jfloat     (*getFieldFloat)(jobject obj, jfieldID fieldID);
    jdouble    (*getFieldDouble)(jobject obj, jfieldID fieldID);
    jboolean   (*getFieldBoolean)(jobject obj, jfieldID fieldID);
    jbyte      (*getFieldByte)(jobject obj, jfieldID fieldID);
    jchar      (*getFieldChar)(jobject obj, jfieldID fieldID);
    jshort     (*getFieldShort)(jobject obj, jfieldID fieldID);
    jlong      (*getFieldLong)(jobject obj, jfieldID fieldID);

    // --- Instance Field Setters ---
    void       (*setFieldObject)(jobject obj, jfieldID fieldID, jobject value);
    void       (*setFieldInt)(jobject obj, jfieldID fieldID, jint value);
    void       (*setFieldFloat)(jobject obj, jfieldID fieldID, jfloat value);
    void       (*setFieldDouble)(jobject obj, jfieldID fieldID, jdouble value);
    void       (*setFieldBoolean)(jobject obj, jfieldID fieldID, jboolean value);
    void       (*setFieldByte)(jobject obj, jfieldID fieldID, jbyte value);
    void       (*setFieldChar)(jobject obj, jfieldID fieldID, jchar value);
    void       (*setFieldShort)(jobject obj, jfieldID fieldID, jshort value);
    void       (*setFieldLong)(jobject obj, jfieldID fieldID, jlong value);

    // --- Static Field Getters ---
    jobject    (*getStaticFieldObject)(jclass clazz, jfieldID fieldID);
    jint       (*getStaticFieldInt)(jclass clazz, jfieldID fieldID);
    jfloat     (*getStaticFieldFloat)(jclass clazz, jfieldID fieldID);
    jdouble    (*getStaticFieldDouble)(jclass clazz, jfieldID fieldID);
    jboolean   (*getStaticFieldBoolean)(jclass clazz, jfieldID fieldID);
    jbyte      (*getStaticFieldByte)(jclass clazz, jfieldID fieldID);
    jchar      (*getStaticFieldChar)(jclass clazz, jfieldID fieldID);
    jshort     (*getStaticFieldShort)(jclass clazz, jfieldID fieldID);
    jlong      (*getStaticFieldLong)(jclass clazz, jfieldID fieldID);

    // --- Static Field Setters ---
    void       (*setStaticFieldObject)(jclass clazz, jfieldID fieldID, jobject value);
    void       (*setStaticFieldInt)(jclass clazz, jfieldID fieldID, jint value);
    void       (*setStaticFieldFloat)(jclass clazz, jfieldID fieldID, jfloat value);
    void       (*setStaticFieldDouble)(jclass clazz, jfieldID fieldID, jdouble value);
    void       (*setStaticFieldBoolean)(jclass clazz, jfieldID fieldID, jboolean value);
    void       (*setStaticFieldByte)(jclass clazz, jfieldID fieldID, jbyte value);
    void       (*setStaticFieldChar)(jclass clazz, jfieldID fieldID, jchar value);
    void       (*setStaticFieldShort)(jclass clazz, jfieldID fieldID, jshort value);
    void       (*setStaticFieldLong)(jclass clazz, jfieldID fieldID, jlong value);

    // --- Object Field Utilities ---
    void       (*setObjectField)(jobject obj, jfieldID fieldID, jobject value);  // alias for setFieldObject
    void       (*getObjectArrayElement)(jobject oop, jobject* array, int start, int end);

    // --- Synchronization ---
    void       (*monitorEnter)(jobject obj);
    void       (*monitorExit)(jobject obj);

} IJVMINTERFACE, *PIJVMINTERFACE;
```

**Description**

A mirror of the Java Native Interface (JNI) — provides a complete set of operations for interacting with Java objects, fields, classes, and arrays from within a target JVM process.

---

### Method Categories

| Category               | Methods                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Class/Field Lookup** | `findClass`, `findField`, `getArrayLen`, `getObjectClass`, `getSuperclass`, `isAssignableFrom`, `isInstanceOf`, `isSameObject` |
| **Allocation**         | `allocObject`                                                           |
| **Instance Field Access** | `getField*` / `setField*` (Object, Int, Float, Double, Boolean, Byte, Char, Short, Long) |
| **Static Field Access**   | `getStaticField*` / `setStaticField*` (same type variants)             |
| **Arrays**             | `getObjectArrayElement`                                                 |
| **Synchronization**    | `monitorEnter`, `monitorExit`                                           |

---

### Notes

- This interface is **stateful** — requires a valid `HotspotContext` with an attached `JvmProccess`.
- `setObjectField` is an alias for `setFieldObject` (provided for naming consistency).
- All methods return JNI-compatible types (`jclass`, `jobject`, `jfieldID`, `jint`, etc.).

## ApiGetExportSymbolsByProcess

```c++
SJStatus ApiNewJvmInterface(In_ PHotspotContext Context,
                            Out_ PIJVMINTERFACE* Interface);
```

**Parameters**

- `[in_] Context` (`HotspotContext*`) — pointer to the export row table
- `[out] Interface` (`IJVMINTERFACE*`) — functions table

**Returns**

`SJStatus ` (`short`) — sets the required function table. if the jvm version is not supported or there are other errors (check the status), the table will not be populated.