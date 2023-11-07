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