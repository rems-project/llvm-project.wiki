| Warning description | Checker | Link |
| :------------------ | :------ | :--- |
|_Accidental loss of tag_|
|Storing capabilities at unaligned addresses|
|Capability‑unaware implementation of copy/swap routines|
|Pointer passed through non‑capability integer type|
|_Provenance issues with_ `(u)intptr_t`|
|Invalid (`NULL`‑derived) capability used as pointer|
|`(u)intptr_t` arithmetic with ambiguous provenance source
|`(u)intptr_t` value with ambiguous provenance used as pointer
|Pointer difference as `(u)intptr_t` capability|
|_Sizeof assumptions_|
|Allocator sizeof operand mismatch|
|Assuming `sizeof(void*) <= 8`|
|_CHERI‑incompatible patterns_|
|Use fixed address|
|Subtraction of pointers pointing to disctinct objects|
|_Other_|
|Part of capability value used in binary operator|
