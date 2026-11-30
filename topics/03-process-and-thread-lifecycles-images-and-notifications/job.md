# Job

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

A job groups [processes](process.md) for accounting and policy. Limits can govern resources such as memory, CPU time, or process count, and a completion port can report membership events. On systems supporting nested jobs, a process can be subject to a hierarchy of limits. The job diagram is useful when identifying which ancestor contributes a restriction.[^sym-9]

The information class matters when interpreting a job query. `NtQueryInformationJobObject` has separate paths for hierarchy accounting and I/O attribution. A hierarchy total may include activity beyond the one process whose stack led to the query. Retain the class alongside the returned number.[^nt-evidence-4]

![Membership in a nested job hierarchy](../../img/job.svg)

Inspect EJOB membership and the configured limits together. A process being in a job establishes a policy relationship. To attribute a particular termination or limit event, correlate the job notification or accounting change with that process.

[^sym-9]: Implementation entry point — `nt!NtAssignProcessToJobObject`, line 1,704,902 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-4]: `ntoskrnl.26200.8737.c`, `nt!NtQueryInformationJobObject` (line 1,867,774).
