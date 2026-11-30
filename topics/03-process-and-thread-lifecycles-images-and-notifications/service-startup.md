# Service startup

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

For a Windows service, process creation and service startup have separate completion points. The Service Control Manager (SCM) can launch a dedicated executable or dispatch a start to an existing shared host. The host’s service control dispatcher creates a new thread to run the selected service’s `ServiceMain`. During initialization the service can report `SERVICE_START_PENDING`, a checkpoint, and an estimated wait time. It reports `SERVICE_RUNNING` when ready.[^source-1]

In an SCM trace, match the service name and host PID. During `SERVICE_START_PENDING`, an advancing `dwCheckPoint` in `SERVICE_STATUS_PROCESS` records progress reported by that service.

[^source-1]: David Probert, *Windows Service Processes*, “The Service Controller” and “Writing a Service”.
