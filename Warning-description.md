## Pointer alignment 
### 1. Cast increases required alignment to capability alignment

Not capability-aligned pointer cast to pointer to capability-aligned type.

**Example:**

```c
typedef struct S_t {
  /* other fields */
  double f[1];  // aligned to 8-byte boundary
} S;

void foo(int n) {
  S* p = malloc(sizeof(S) + (n-1)*sizeof(double) + n*sizeof(T*));

  /* 1. &p->f[n] is 8-bytes aligned
   * 2. T** type requires 16-byte alignment
   */
  T** t = (T**)&p->f[n];
}
```

**Warning message:** 
> Pointer value aligned to a 8 byte boundary cast to type 'T * __capability * __capability' with 16-byte capability alignment

### 2. Not capability-aligned pointer used as capability storage
Underaligned pointer value assigned to a pointer that must be capability-aligned.

```c
uint8_t extra[100]; // aligned to 1-byte boundary

void alloc(void** pp) {
    *pp = &extra[0]; // assign
}

intptr_t *foo(void) {
  intptr_t *cp; // requires 16-byte alignment
  alloc((void**)&cp); // cp initialised with underaligned value
  return cp;
}
```

**Warning message:** 
> Pointer value aligned to a 1 byte boundary stored as value of type 'intptr_t * __capability'. Memory pointed by it is supposed to hold capabilities, for which 16-byte capability alignment will be required

### 3. Not capability-aligned pointer stored as 'void*'
This checker assumes that `void*` fields and global variables are intended to hold pointers to arbitrary data, potentially including capability-containing objects. 
Assigning an address of an underaligned allocation to such variable is reported (unless this allocation is already initialized).

**Example:**
```c 
struct S {
  void *p; // *p may be used to hold capabilities
};

uint8_t extra[100]; // aligned to 1-byte boundary

void foo(struct S *pS) {
  pS->p = &extra[0]; // assigning underaligned allocation to void* field
}
```

**Warning message:** 
> Pointer value aligned to a 1 byte boundary stored as value of type 'void * __capability'. Memory pointed by it may be used to hold capabilities, for which 16-byte capability alignment will be required

### 4. Copying capabilities through underaligned memory

**Example:**
```c
uint8_t extra[100]; // aligned to 1-byte boundary

void foo(intptr_t *pCap, int n) {
  memcpy(extra, pCap, n * sizeof(intptr_t));
}
```

**Warning message:** 
>  Copied memory object pointed by 'intptr_t * __capability' pointer contains capabilities that require 16-byte capability alignment. Destination address alignment is 1. Storing a capability at an underaligned address leads to tag stripping.