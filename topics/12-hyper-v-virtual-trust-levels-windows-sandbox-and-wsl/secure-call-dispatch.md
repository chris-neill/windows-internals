# Following an NT secure call into VTL1

[Hyper-V, Virtual Trust Levels, Windows Sandbox, and WSL](../../12-hyper-v-virtual-trust-levels-windows-sandbox-and-wsl.md)

A request from the NT kernel in VTL0 to the Secure Kernel in VTL1 involves two dispatch decisions. NT identifies the service it wants. Hyper-V handles the change of virtual trust level for the current virtual processor. Several services can cross that same boundary.

In Connor McGarr’s Intel x64 analysis, `nt!VslpEnterIumSecureMode` receives an operation type and a secure-call code. The NT caller and those arguments give the request its meaning. At the hypervisor boundary, the code for `HvCallVtlCall` identifies the request to enter the higher VTL. At that point a debugger has evidence of the requested transition; identifying the service still requires the NT arguments or its dispatch on the secure side.

McGarr also explains an otherwise surprising return address. Before yielding to VTL0, the Secure Kernel calls `securekernel!ShvlpVtlReturn`, leaving `securekernel!SkpReturnFromNormalMode` on its stack. When Hyper-V next resumes that VTL1 context, execution continues after the hypercall instruction. The following return takes the saved address and reaches the routine that handles re-entry. A frame there identifies where execution resumed. To determine why, follow the decoded request. These symbols and the return sequence describe the implementation McGarr examined. [McGarr’s secure-call analysis](https://connormcgarr.github.io/secure-calls-and-skbridge/)
