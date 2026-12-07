# Type initializer routines

[Field notes — The Object Manager, Namespaces, and Handles](../02-the-object-manager-namespaces-and-handles.md)

In the type initializer, `ParseProcedure` handles a remaining name during lookup and `QueryNameProcedure` supplies a name when queried. For a handle being closed, distinguish `OkayToCloseProcedure`, which can participate in the decision, from `CloseProcedure`, which receives the close notification.

[Chapter discussion — Object type callback](../../topics/02-the-object-manager-namespaces-and-handles/object-type-callback.md)

**Build and component scope.** Use the chapter’s build-specific citations for name lookup and reference semantics. Layout sketches and handle-table capacities in these notes depend on the architecture and release.
