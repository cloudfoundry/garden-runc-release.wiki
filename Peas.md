# Peas

## Definition

A 'pea' is a special term in _garden_ for a process that is run alongside an existing container,
sharing most namespaces and cgroups, but with its own mount namespace and root filesystem.

## How to Create a Pea

There is no special API endpoint for creating _pea_ processes, as distinct from ordinary processes.
The normal POST to `/containers/:handle/processes` is used and this ends up calling
[`Run()`](https://github.com/cloudfoundry/guardian/blob/2cab4bbdfcc3ecf9032f6299d3ff5881d5f31043/gardener/container.go#L27) in the `gardener/container` code.
The _containerizer_ is invoked and will [check](https://github.com/cloudfoundry/guardian/blob/2cab4bbdfcc3ecf9032f6299d3ff5881d5f31043/rundmc/containerizer.go#L210) if [`Image`](https://github.com/cloudfoundry/guardian/blob/2cab4bbdfcc3ecf9032f6299d3ff5881d5f31043/vendor/code.cloudfoundry.org/garden/container.go#L165-L167) in the process spec is non-empty.
If so, a pea is created, rather than a process `Exec`ed in the container.

You can create a pea using the [`gaol`](https://github.com/contraband/gaol) CLI as follows:

```
# create a container
gaol create -n main

# run and attach to a process in 'main' using the image 'busybox'
gaol run main -ai docker://busybox -c 'echo hello'

> hello
```

## Why Peas?

A good example is Envoy.
Cloudfoundry uses Envoy for container networking.
Envoy has its own container image, and the envoy process is launched alongside each main container to give it network ingress and egress.
Envoy needs to be in the same network namespace as the main container in order to do its networking job, but it can't be `Exec`ed in the container, as its binary and configuration is not included there.
Therefore a pea is a good solution:
Envoy has its own root filesystem so it can execute, but it shares networking with the container.

Healthchecks are also performed in peas for similar reasons.
The healthcheck will often check for an OK response from an endpoint on the container.
The checking code is not included in the running container, as it is a cloudfoundry concern, so a separate rootfs is required.
Yet being in the same network namespace is advantageous, and means localhost addresses can be used, and potentially healthz endpoints need not be exposed publicly.
