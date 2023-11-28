Porting to CHERI for many projects is relatively easy and requires minimal changes to the source code. Most of the incompatibility issues are detected at compile time, and compiler warnings are usually very helpful to understand and fix the problem.
However, some issues, especially in low-level code, are not flagged by the compiler and only surface at runtime, hopefully during testing. In this case, the chances of uncovering the issue depend on the test coverage of the project.

A static analysis tool could be helpful to increase the number of incompatibility issues detected at the early stage of the porting process, get an insight into the root cause of the problem, and a suggestion on how this might be fixed.

CHERI CSA tool is based on a Clang Static Analyzer and provides useful checkers to uncover CHERI-incompatible code patterns not detected by the compiler. 

* [Checker descriptions](CHERI-CSA-Checkers)
* [Detected issues](List-of-detected-issues)
