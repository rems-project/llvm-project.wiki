* Tracks integers and pointers stored as `(u)intptr_t` type
* Fires a warning for `(u)intptr_t` binary operations with ambiguous provenance source (same as clang) and tells which side carries (or not) the provenance along the path
* Fires a warning when the `(u)intptr_t` value obtained from the ambiguous-provenance-operation is cast to pointer type
* Fires a warning when `NULL`-derived `(u)intptr_t` capability is cast to pointer type

See _CHERI C/C++ Programming Guide_ §4.2.3.