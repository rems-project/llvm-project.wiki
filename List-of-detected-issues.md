### Accidental loss of tag
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Storing capabilities at unaligned addresses| [optin.portability.PointerAlignment](CHERI-CSA-Checkers#pointer-alignment) | _CHERI C/C++ Programming Guide_ §4.2.2 | 
|Capability‑unaware implementation of copy/swap routines| [cheri.CapabilityCopy](CHERI-CSA-Checkers#capability-copy) | _CHERI C/C++ Programming Guide_ §4.2 |
|Pointer passed through non‑capability integer type| [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) | _CHERI C/C++ Programming Guide_ §4.2.3 |

### Provenance issues with `(u)intptr_t`
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Invalid (`NULL`‑derived) capability used as pointer| [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) | _CHERI C/C++ Programming Guide_ §4.2.3 |
|`(u)intptr_t` arithmetic with ambiguous provenance source | [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) | _CHERI C/C++ Programming Guide_ §4.2.3 |
|`(u)intptr_t` value with ambiguous provenance used as pointer | [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) | _CHERI C/C++ Programming Guide_ §4.2.3 |
|Pointer difference as `(u)intptr_t` capability| [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) |

### Sizeof assumptions
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Allocator sizeof operand mismatch| [unix.MallocSizeof](https://clang.llvm.org/docs/analyzer/checkers.html#unix-mallocsizeof-c) |
|Assuming `sizeof(void*) <= 8`|

### CHERI‑incompatible patterns
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Use fixed address| [alpha.core.FixedAddr](https://clang.llvm.org/docs/analyzer/checkers.html#id143) |
|Subtraction of pointers pointing to disctinct objects| [alpha.core.PointerSub](https://clang.llvm.org/docs/analyzer/checkers.html#id146) |

### Other
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Part of capability value used in binary operator| [cheri.CapabilityCopy](CHERI-CSA-Checkers#capability-copy) | _CHERI C/C++ Programming Guide_ §4.6 |
