# Pointer Alignment 

**optin.portability.PointerAlignment**

Reports pointer casts of underaligned values to types with strict alignment requirements.

Special case for CHERI: casts to pointer to capability. Storing capabilities at not capability-aligned addressed will result in stored capability losing its tag.

```c
double a[2048];
void** foo(void) {
  char *p0 = (char*)a;
  // Pointer p0 is aligned to a 8 byte boundary;
  // type 'void **' requires capability alignment (16 bytes)
  return (void**)p0; 
}
```

See _CHERI C/C++ Programming Guide_ §4.2.2.

# Provenance Source

**cheri.ProvenanceSource**

* Tracks integers and pointers stored as `(u)intptr_t` type
* Fires a warning for `(u)intptr_t` binary operations with ambiguous provenance source (same as clang) and tells which side carries (or not) the provenance along the path
* Fires a warning when the `(u)intptr_t` value obtained from the ambiguous-provenance-operation is cast to pointer type
* Fires a warning when `NULL`-derived `(u)intptr_t` capability is cast to pointer type

See _CHERI C/C++ Programming Guide_ §4.2.3.

## Options

| Option | Type | Default | Description |
| :----- | :--- | :------ | :---------- |
| ShowFixIts|bool|false|Enable fix-it hints for this checker|

**Example:**
```bash
-analyzer-config cheri.ProvenanceSource:ShowFixIts=true
```

# Capability Copy

**cheri.CapabilityCopy**

Detects tag-stripping loads and stores that may be used to copy or swap capabilities

```c
void memcpy_impl(void* src0, void *dst0, size_t len) {
  char *src = src0;
  char *dst = dst0;

  while (len--)
    *dst++ = *src++; // Tag-stripping store of a capability
}
```

See _CHERI C/C++ Programming Guide_ §4.2.

## Options

| Option | Type | Default | Description |
| :----- | :--- | :------ | :---------- |
| ReportForCharPtr|bool|true| Report tag-stripping copy for char* function parameters. Suppression of warnings                                                     for C-strings is used to reduce the number of false alarms, but it's not very reliable|

**Example:**
```bash
-analyzer-config cheri.CapabilityCopy:ReportForCharPtr=true
```
