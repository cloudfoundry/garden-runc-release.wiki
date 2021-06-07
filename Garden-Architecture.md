Garden is a simple single-host [OCI](https://opencontainers.org/) container manager implementing the [Garden API](https://github.com/cloudfoundry/garden/).

There are two Garden deployments scenarios:

- bosh job - as part of a CF deployments
- standalone server - the only user known to this deployment scenario is [Concourse CI](https://concourse-ci.org/). However, Concourse are moving away from Garden and are advising their users to migrate to `containerd`.

Another aspect of Garden deployment scenario is `rootful` vs. `rootless`, i.e. whether Garden server runs as the root user or as a non-privileged one. Running as `root` is the default; native rootless support never got out of the internal experiment phase. A rootless-like support was introduced via [BPM](https://github.com/cloudfoundry/bpm-release), this feature however is still experimental - cf-deployment [experimental ops file](https://github.com/cloudfoundry/cf-deployment/blob/main/operations/experimental/rootless-containers.yml) - and will probably remain experimental forever.

# Garden

![Garden](diagrams/garden.svg)

Garden consists of API and backend (`Guardian`).

The API and the [Garden client](https://github.com/cloudfoundry/garden/blob/master/client.go) provide the capability to manage containers and perform actions such as `run process`, `attach to a process`, manage IO, manage network, get metrics, etc. The API talks to the [Guardian server](https://github.com/cloudfoundry/guardian/blob/master/guardiancmd/server.go) over tcp sockets or HTTP, and more precisely to the [Gardener backend](https://github.com/cloudfoundry/guardian/blob/master/gardener/gardener.go).

`Guardian` consists of:

- [Gardener](https://github.com/cloudfoundry/guardian/blob/master/gardener/gardener.go) - the backend, handles incoming requests
- [Containerizer](https://github.com/cloudfoundry/guardian/blob/2f945c09a983e47325c314bf1237c31fe5acda62/gardener/gardener.go#L48-L66) - manages containers
- [Volumizer](https://github.com/cloudfoundry/guardian/blob/2f945c09a983e47325c314bf1237c31fe5acda62/gardener/gardener.go#L79-L82) - takes care of containers filesystem
- [Networker](https://github.com/cloudfoundry/guardian/blob/2f945c09a983e47325c314bf1237c31fe5acda62/gardener/gardener.go#L68-L77) - deals with containers network configuration

# Containerizer

![Containerizer](diagrams/containerizer.svg)

The containerizer uses the [OCIRuntime interface](https://github.com/cloudfoundry/guardian/blob/af39e7c43e9540444420b07183cb388ad981ebac/rundmc/containerizer.go#L52-L64) to manage containers. The interface has two implementations:

- `RunRunC` - calls the [runc](https://github.com/opencontainers/runc) binary
- `RunContainerd` - talks to the [containerd](https://github.com/containerd/containerd) server

## RunRunC

The [RunRunC implementation](https://github.com/cloudfoundry/guardian/blob/master/rundmc/runrunc/runrunc.go) of the the `OCIRuntime` interface uses the `runc` external binary to manage containers. In fact, the path to the binary is configured in the Garden configuration and therefore `RunRunC` can talk to any binary that implements the `runc` binary interface, such as [winc](https://github.com/cloudfoundry/winc) to support windows containers.

### Dadoo

[Da Doo ron ron](https://www.youtube.com/watch?v=L0dikX80Ed8) sounds like `dadoo runs runc` which makes `dadoo` a perfect name for a component that invokes the `runc` binary. It also acts as a shim between Garden and the container itself. For every process running in a Garden container there is a running `dadoo` process which is the parent of the container process. The `dadoo` process does not exit when `Guardian` shuts down thus allowing it to connect to processes that already exist upon garden server restart.

### Depot

The depot is a container state storage located at `/var/vcap/data/garden/depot` on the host machine. Whenever a container is created, or a process is run, `Guardian` would put container related data (such as the container `config.json`, the container creation time, exit code, etc.) there.

## RunContainerd

As the name suggests, [RunContainerd](https://github.com/cloudfoundry/guardian/blob/master/rundmc/runcontainerd/runcontainerd.go) talks to `containerd`. Under the hood it invokes the [containerd client](https://github.com/containerd/containerd/blob/master/client.go).

We did not want to spread `containerd` types all over the place in `Guardian`, that is why we came up with the [nerd](https://github.com/cloudfoundry/guardian/blob/master/rundmc/runcontainerd/nerd/nerd.go) which translates Golang and [OCI runtime](https://github.com/opencontainers/runtime-spec) primitives into invocations of the containerd client.

# Networker

![Networker](diagrams/networker.svg)

The `Networker` configures container network settings so that containers can access the network and receive incoming requests. There are two [Networker interface](https://github.com/cloudfoundry/guardian/blob/2f945c09a983e47325c314bf1237c31fe5acda62/gardener/gardener.go#L68-L77) implementations - `Kawasaki` and the `external networker`

## Kawasaki

[Kawasaki](https://github.com/cloudfoundry/guardian/blob/master/kawasaki/networker.go) is named after [Guy Kawasaki](https://en.wikipedia.org/wiki/Guy_Kawasaki), an evangelist and author of books and essays about networking (but as in social networks, not Ethernet). Kawasaki is an amazing networker! Later on the container networking team in the CF Foundation created [Ducati](https://github.com/cloudfoundry-attic/ducati-release), the next gen CF container networking solution. The name was a humorous response to `Kawasaki`. `Kawasaki` is a naive implementation which talks to `iptables` on the host machine to configure firewall rules for containers. It is turned off in CF-Deployment, we mainly use it for test purposes.

## External Networker

The [external networker](https://github.com/cloudfoundry/guardian/blob/master/netplugin/external_networker.go) is a facility to invoke an external networking binary (its path is configured in the Garden configuration). In CF Deployment this is the [`runc-cni`](https://github.com/cloudfoundry/cf-networking-release/tree/develop/src/garden-external-networker) binary, part of [cf-networking](https://github.com/cloudfoundry/cf-networking-release).

In rootful deployments Garden invokes the network binary directly, this is however not possible in `bpm` deployments due to linux namespaces limitations. Instead, in `bpm` context the external networker would talk to the [network plugin shim](https://github.com/cloudfoundry/netplugin-shim/tree/fbb40ab01bf7fc18d730c8110431e4ff90bb7b2c) via the [shim client](https://github.com/cloudfoundry/netplugin-shim/tree/master/garden-plugin) which implements the same binary interface as the cf-networker binary (`runc-cni`). This [comment from Ed King](https://github.com/cloudfoundry/cf-networking-release/pull/45#issuecomment-403754033) explains why we need this infrastructure.

# Volumizer

![Volumizer](diagrams/volumizer.svg)

The `Volumizer` manages container filesystem via fetching, unpacking and mounting layers of root filesystem images, such as docker ones. Similarly to the `networker`, the `Volumizer` calls out to a binary (its path is configured in the Garden configuration) via the [image plugin](https://github.com/cloudfoundry/guardian/blob/master/imageplugin/image_plugin.go). We are aware of two binaries that implement the binary interface used by the image plugin:

- [grootfs](https://github.com/cloudfoundry/grootfs), used for linux containers
- [groot-windows](https://github.com/cloudfoundry/groot-windows), used for windows containers. `groot-windows` is built around [groot](https://github.com/cloudfoundry/groot), a framework for building custom image plugins for Garden.
