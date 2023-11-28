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

Currently, this checker (deliberately) does not take into account:
* alignment of static and automatic allocations, enforced by current ABI (other than implied by variable types),
* alignment of fields that is guaranteed implicitly by the alignment of the whole object and current field offset.

Therefore, a variable or field may always be correctly aligned at runtime due to current ABI restrictions or structure layout, but still
 reported by the checker. This is not considered a False Positive, as relying on this could make the code less portable and easier to break in the future. Specifying expected alignment explicitly is recommended for this case.

**Example:**
```c
#define N 100
struct S { // aligned as (void*)
  int a[N];
  
  // offsetof(struct S, f) == 400  =>  field f is always 16-byte aligned
  char f[N]; /* Warn: Original allocation of type 'char [100]' which has an alignment requirement 1 bytes */

  void *p;
} s;

/* Warn: Pointer value aligned to a 1 byte boundary cast to type 'uintptr_t * __capability' with required capability alignment 16 bytes*/
uintptr_t *t = (uintptr_t*)&s.f;
```

See _CHERI C/C++ Programming Guide_ §4.2.2.

## Reported Bug Types

| BugType | Category | Notes |
| :------ | :------- | :---- |
| Cast increases required alignment | Type Error | |
| Cast increases required alignment to capability alignment | CHERI portability | Special case for CHERI |

# Provenance Source

**cheri.ProvenanceSource**

* Tracks integers and pointers stored as `(u)intptr_t` type
* Fires a warning for `(u)intptr_t` binary operations with ambiguous provenance source (same as clang) and tells which side carries (or not) the provenance along the path
* Fires a warning when the `(u)intptr_t` value obtained from the ambiguous-provenance-operation is cast to pointer type
* Fires a warning when `NULL`-derived `(u)intptr_t` capability is cast to pointer type

See _CHERI C/C++ Programming Guide_ §4.2.3.

## Reported Bug Types

| BugType | Notes |
| :------ | :---- |
| CHERI-incompatible pointer arithmetic  | RHS and LHS are `(u)intptr_t` values derived from pointers |
| Capability derived from wrong argument | RHS is a `(u)intptr_t` value derived from pointer (LHS is NULL-derived or unknown) |
| Binary operation with ambiguous provenance | RHS is NULL-derived or unknown |
| Invalid capability used as pointer | `(u)intptr_t` value derived from NULL cast to pointer type |
| Capability with ambiguous provenance used as pointer | Result of an `(u)intptr_t` binary operation with ambiguous provenance cast to pointer type |
| Pointer difference as capability | RHS and LHS of a subtraction operation are `(u)intptr_t` values derived from pointers |

## Options

| Option | Type | Default | Description |
| :----- | :--: | :-----: | :---------- |
| `ShowFixIts` | `bool` | `false` |Enable fix-it hints for this checker|
| `ReportForAmbiguousProvenance` | `bool` | `true` | Report for binary operations with ambiguous provenance for which the default capability derivation from LHS is fine. Automatically set to `false` if `[-Wcheri-provenance]` compiler warning is disabled.

**Example:**
```bash
-analyzer-config cheri.ProvenanceSource:ShowFixIts=true
```

# Capability Copy

**cheri.CapabilityCopy**

* Detects tag-stripping loads and stores that may be used to copy or swap capabilities.
* Detects capability representation bytes being used in binary operator (e.g. as the input to a hash function or similar computations).

| BugType | Notes |
| :------ | :---- |
| Tag-stripping copy of capability | _CHERI C/C++ Programming Guide_ §4.2 |
| Part of capability value used in binary operator | _CHERI C/C++ Programming Guide_ §4.6 |

**Example:**
```c
void memcpy_impl(void* src0, void *dst0, size_t len) {
  char *src = src0;
  char *dst = dst0;

  while (len--)
    *dst++ = *src++; // Tag-stripping store of a capability
}
```

## Options

| Option | Type | Default | Description |
| :----- | :--: | :-----: | :---------- |
| `ReportForCharPtr` | `bool` | `true` | Report tag-stripping copy for `char*` function parameters. Suppression of warnings                                                     for C-strings is currently used to reduce the number of false alarms, but it's not very reliable|

**Example:**
```bash
-analyzer-config cheri.CapabilityCopy:ReportForCharPtr=true
```

# Pointer Size Assumptions

**cheri.PointerSizeAssumptions**

This checker detects code where the pointer size was checked against constant, 
but the case of capabilities was not addressed explicitly.

**Example:**
```c
long i64;
void *p;
// This code fails to consider the case of 128-bit pointers
if (sizeof(i64) == sizeof(p)) { 
  // [...]
} else {
  // [...]  
}
```

| BugType | Notes |
| :------ | :---- |
| Only a limited number of pointer sizes checked | AST-checker|