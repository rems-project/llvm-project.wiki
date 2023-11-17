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

### CHERI‑incompatible patterns
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Use fixed address| [alpha.core.FixedAddr](https://clang.llvm.org/docs/analyzer/checkers.html#id143) |
|Subtraction of pointers pointing to disctinct objects| [alpha.core.PointerSub](https://clang.llvm.org/docs/analyzer/checkers.html#id146) |
|CHERI-incompatible pointer arithmetic (e.g. XOR-linked lists)| [cheri.ProvenanceSource](CHERI-CSA-Checkers#provenance-source) | _CHERI C/C++ Programming Guide_ §4.2.3 |

### Sizeof assumptions
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Allocator sizeof operand mismatch| [unix.MallocSizeof](https://clang.llvm.org/docs/analyzer/checkers.html#unix-mallocsizeof-c) |
|Assuming `sizeof(void*) <= 8`| [cheri.PointerSizeAssumptions](CHERI-CSA-Checkers#pointer-size-assumptions) |

### Other
| Warning description | Checker | Explanation |
| :------------------ | :------ | :--- |
|Part of capability value used in binary operator| [cheri.CapabilityCopy](CHERI-CSA-Checkers#capability-copy) | _CHERI C/C++ Programming Guide_ §4.6 |


***

[1] Robert N. M. Watson, Alexander Richardson, Brooks Davis, John Baldwin, David Chisnall, Jessica Clarke, Nathaniel Filardo, Simon W. Moore, Edward Napierala, Peter Sewell and Peter G. Neumann. _CHERI C/C++ Programming Guide._ Technical Report UCAM-CL-TR-947. University of Cambridge, Computer Laboratory, 2020.
https://github.com/CTSRD-CHERI/cheri-c-programming