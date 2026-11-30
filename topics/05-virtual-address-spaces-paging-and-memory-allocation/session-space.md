# Session space

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

Session space gives kernel components a place for state shared within a Windows session, including windowing data. In layouts using a session-specific virtual range, the same numeric address can denote a different backing page in another session. When a GUI-related pointer appears invalid in a dump, first establish the session and process context in which it was recorded.[^sym-5]

[^sym-5]: Attaching to a session — `nt!PsAttachSession`, line 877,034 in `ntoskrnl.26200.8737.c`.
