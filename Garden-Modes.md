# Garden Modes

## Some Historic Context

Originally, Cloud Foundry used _warden_ as its container runtime.
This was a linux container runtime written from scratch.
In time, community container runtimes emerged and it made sense to use one of them instead.
Warden was rewritten in golang, renamed to _garden_,
and made to invoke [_runc_](https://github.com/opencontainers/runc) to create containers and run processes in them.

Garden still had to maintain details about container state when using _runc_.
Another project which wraps _runc_ and manages that state is [_containerd_](https://github.com/containerd/containerd).
It made sense to continue the approach of replacing garden code with community maintained code by adopting _containerd_ in garden.

For the sake of making small steps, it was decided to integrate _containerd_ in two stages.
First it would be used just for the purpose of container creation.
This is known as _containerd_ mode.
Then finally it would be used to run processes in those containers too.
This is known as _containerd-for-processes_ mode.
The original mode using only _runc_ became known as _runc_ mode.

The goal was to eventually deprecate _runc_ mode, along with _containerd_ mode,
and have _containerd_ fully managing conatiners and processes in _containerd-for-processes_ mode.
At time of writing, we have confidence that _containerd-for-processes_ mode is production ready,
but _containerd_ mode is the default mode in [cf-deployment](https://github.com/cloudfoundry/cf-deployment),
and there is an option to run garden in _runc_ mode.

## Setting the Garden Mode

The garden mode is selected by specifying _containerd_ flags in the config file (or command line arguments).
See the [config file structure](https://github.com/cloudfoundry/guardian/blob/9bb7efcc2d8ee845477e649af161f79240edbeba/guardiancmd/command.go#L186-L189).
If `containerd-socket` is defined with the path to the _containerd_ socket, garden will be in one of the _containerd_ modes.
The exact mode depends on the value of `use-containerd-for-processes`.
If true, garden is in _containerd-for-processes_ mode;
if false, the default if omitted, garden is in _containerd_ mode.
When `containerd-socket` is not defined, garden is in _runc_ mode.

## Features of the Three Modes

### Runc Mode

In _runc_ mode, garden [wires runrunc](https://github.com/cloudfoundry/guardian/blob/9bb7efcc2d8ee845477e649af161f79240edbeba/guardiancmd/command.go#L643-L651) as the [containerizer](./Garden-Architecture#containerizer).
A key feature is the _depot_.
This is normally stored at `/var/vcap/data/garden/depot`.
This is a directory storing the state of all running containers and processes.
When a container is created, a directory is created in the depot with the name of the container handle.
The container's _OCI bundle_, i.e. its spec, is serialized in that directory as 'config.json'.
This is used by _runc_ to create the container, writing logs to 'create.log',
and writing the container process ID in 'pidfile'.

In _runc_ mode when a user creates a container the garden server calls out to `runc run` directly using a special [init process](https://github.com/cloudfoundry/guardian/blob/c3b38898d33e0733a8a7e90902f5d905eef6e90a/cmd/init/init.c),
which has the job to make sure there are no zombie processes.

When a user wants to exec a process in a running container, garden cannot just exec _runc_ directly,
because if the process exits while the garden server is down its streams and exit code are lost forever.
There needs to be another process that shares the garden container process lifecycle
and takes care of reading its exit code and copying the content of its streams.
In garden this is handled by [_dadoo_](https://github.com/cloudfoundry/guardian/blob/c3b38898d33e0733a8a7e90902f5d905eef6e90a/cmd/dadoo/main_linux.go).
So when users are exec'ing processes the garden server is effectively running `dadoo exec runc exec`
which makes _dadoo_ the parent of the container process.
_Dadoo_ will wait for the container process to exit and writes its exit code as well as the standard streams contents
to several pipes that live in the depot under `<container-handle>/<process-id>/`.
The garden server uses those pipes to obtain information about container processes.

Running a pea process is similar to running a normal process,
but since a pea has its own rootfs it needs to have its own _runc_ bundle in the depot.
A directory is created for the pea process under `<container-handle>/<process-id>`
and the bundle is serialized to `config.json` there.
The pea is invoked using `dadoo run runc run` with the process directory,
and the standard streams and the exit code are output to pipes as for normal processes.
The pea process ends up as a top-level process in the pea container,
but it does share its process namespace with its parent (sandbox) container.

If a user wants to list containers or attach to processes, the garden server will consult the depot directory,
find the right container entry by handle and potentially read the pipes in it.

### Containerd for Processes Mode

_Containerd_ is a container management daemon wrapping _runc_.
It handles all the state management that garden had to deal with in _runc_ mode.

There are some differences in terminology when using _containerd_:

- A 'container' is basically a container definition or bundle
  - Creating one in _containerd_ does not provide a running container
- A running container is a _containerd_ _task_.
- Processes running in a container are still _processes_.

_Containerd_ has its own directory structure for state storage (usually rooted at `/var/vcap/data/containerd`).
For example, container bundles will be stored by _containerd_ in `<containerd-root-dir>/state/io.containerd.runtime.v2.task/<namespace>/<container-handle>/config.json`
where `<namespace>` is usually 'garden'.
This means garden no longer has to store any information about container state in the depot.
_Kawasaki_ does however create `hosts` and `resolv.conf` files there, so the depot is not completely gone in this mode.

Garden also has no need for `dadoo` in _containerd-for-processes_ mode.
_Containerd_ provides a shim component that handles the input/output of container processes and persistence across daemon restarts.
Unlike _dadoo_ there is one shim per container that takes care of all the processes.
Keep in mind that pea processes are technically containers disguised as processes,
so each pea process will have its own shim sharing namespaces with the sandbox container.

_Containerd_ provides the `ctr` CLI command, which may be useful for querying _containerd_ about containers, tasks and processes.

### Containerd Mode

This is the mixed mode, where garden creates containers with _containerd_
but uses _dadoo_ and _runc_ to run processes on the containers.
_Dadoo_ is also used to run peas, which bypasses _containerd_ for the pea container creation.

Since _containerd_ is taking care of container state, the bundle is not serialized in the depot.
However, process directories are created in the depot under the container handle directory
and contain the same files as in the _runc_ mode.
