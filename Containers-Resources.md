# What's a container?

Thinking of containers as "lightweight virtual machines" can be misleading. This material helps understanding how containerisation works on Linux and how it compares to other ([OS-level](https://en.wikipedia.org/wiki/OS-level_virtualization) or [hardware](https://en.wikipedia.org/wiki/Hardware_virtualization)) [virtualisation](https://en.wikipedia.org/wiki/Virtualization) solutions.

_"The greatest trick containers ever pulled was convincing the world they existed."_

- [_Cgroups, namespaces, and beyond: what are containers made from?_](https://www.youtube.com/watch?v=sK5i-N34im8) by [Jérôme Petazzoni](https://twitter.com/jpetazzo)
- [_Setting the Record Straight: containers vs. Zones vs. Jails vs. VMs_](https://blog.jessfraz.com/post/containers-zones-jails-vms/) by [Jesse Frazelle](https://twitter.com/jessfraz)
- [_What even is a container: namespaces and cgroups_](https://jvns.ca/blog/2016/10/10/what-even-is-a-container/) by [Julia Evans](https://twitter.com/b0rk)

## Building a container from scratch

It's actually not that hard! A Linux process can be isolated with a few [system calls](https://en.wikipedia.org/wiki/System_call), even from the shell.

- [_Building Containers From Scratch (for fun and profit)_](https://skillsmatter.com/skillscasts/7101-building-containers-from-scratch-for-fun-and-profit) and [_Build Your Own Container Using Less than 100 Lines of Go_](https://www.infoq.com/articles/build-a-container-golang) by [Julian Friedman](https://twitter.com/doctor_julz) (ex-Garden PM and engineer)
- [_Containers From Scratch_](https://www.youtube.com/watch?v=8fi7uSYlOdc) by [Liz Rice](https://twitter.com/lizrice) ([code](https://github.com/lizrice/containers-from-scratch))
- [_DIY Linux Containers_](https://github.com/georgethebeatle/diycontainers) by [Georgi Sabev](https://github.com/georgethebeatle) (Garden engineer)

# Digging deeper

More details on the technologies underlying Linux containers.

## Namespaces

- The [_Linux Namespaces_](https://medium.com/@teddyking/linux-namespaces-850489d3ccf) series by [Ed King](https://twitter.com/edking2) (ex-Garden engineer)
- [_Namespaces in Operation_](https://lwn.net/Articles/531114/) by [Michael Kerrisk](https://twitter.com/mkerrisk)
- The [`namespaces(7)`](http://man7.org/linux/man-pages/man7/namespaces.7.html) man page

## Cgroups

- [_Introduction to Control Groups_](https://github.com/0xAX/linux-insides/blob/master/Cgroups/linux-cgroups-1.md) from [`0xAX/linux-insides`](https://github.com/0xAX/linux-insides)
- The [`cgroups(7)`](https://man7.org/linux/man-pages/man7/cgroups.7.html) man page
- Linux Kernel documentation on CGroups
  - [cgroups v1](https://www.kernel.org/doc/Documentation/cgroup-v1/00-INDEX)
  - [cgroups v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)

## Filesystems

- [_Visualizing Docker Containers and Images_](http://merrigrove.blogspot.co.uk/2015/10/visualizing-docker-containers-and-images.html) by Daniel Eklund
- [_Container FS: Adapt or Die_](https://www.youtube.com/watch?v=lctMC1WNd1U) by [Claudia Beresford](https://queenofdowntime.com) & [Tiago Scolari](https://twitter.com/tscolari) (both ex-Garden engineers) - this also provides some interesting historical context on Garden!
- [Linux Kernel documentation on Overlay](https://www.kernel.org/doc/Documentation/filesystems/overlayfs.txt)

## Rootless

- _The Route to Rootless Containers_: a [blog post](https://www.cloudfoundry.org/blog/route-rootless-containers/) by [Ed King](https://twitter.com/edking2) and [a talk](https://www.youtube.com/watch?v=j4GO2d3YjmE) by [Ed King](https://twitter.com/edking2) and [Julian Friedman](https://twitter.com/doctor_julz)
- _The Route to Rootless Containers_: a [blog post](https://queenofdowntime.com/blog/the-route-to-rootless-containers) by [Claudia Beresford](https://queenofdowntime.com/blog)
- [_Getting Towards Real Sandbox Containers_](https://blog.jessfraz.com/post/getting-towards-real-sandbox-containers/) by [Jesse Frazelle](https://twitter.com/jessfraz)
- The [Rootless Containers](https://rootlesscontaine.rs/) website, maintained by [Aleksa Sarai](https://github.com/cyphar), [Akihiro Suda](https://github.com/AkihiroSuda) and [Giuseppe Scrivano](https://github.com/giuseppe)

## Other Linux resources

- [_Don’t Fear the Subreaper_](https://medium.com/@william.la.martin/dont-fear-the-subreaper-19c8127c031e) by [William Martin](https://twitter.com/wlamartin) (ex-Garden engineer)
- [The Linux Kernel documentation](https://www.kernel.org/doc/html/latest/)
- [man7](https://man7.org/) by [Michael Kerrisk](https://twitter.com/mkerrisk)
- [`0xAX/linux-insides`](https://github.com/0xAX/linux-insides)

# What does the landscape look like?

- [Open Containers Initiative](https://www.opencontainers.org/) (OCI)
  - [Runtime Specification](https://github.com/opencontainers/runtime-spec)
  - [Image Format Specification](https://github.com/opencontainers/image-spec)
  - [Distribution Specification](https://github.com/opencontainers/distribution-spec)
- [`runc`](https://github.com/opencontainers/runc)
- [`containerd`](https://containerd.io/)
- [`github.com/containers`](https://github.com/containers)

# Practicing with the Garden Team Onboarding Tracker

The Onboarding Tracker is a way to practice what you have learned about Garden and containers. Use [garden-onboarding-tracker](https://github.com/masters-of-cats/garden-onboarding-tracker) to populate a Pivotal Tracker project with Garden onboarding stories.

# Blog Posts from Garden Engineers

- _Container Root Filesystems in Production_: a [blog post](https://queenofdowntime.com/blog/container-rootfilesystems-in-prod) by [Claudia Beresford](https://queenofdowntime.com/blog)
- _Why is OverlayFS Slow Now?_: a [blog post](https://www.cloudfoundry.org/blog/an-overlayfs-journey-with-the-garden-team/) by [Claudia Beresford](https://queenofdowntime.com/blog)
- _Envoy Proxy Deadlocked My Cloud_: a [blog post](https://queenofdowntime.com/blog/inotify-release-deadlock-envoy) by [Claudia Beresford](https://queenofdowntime.com/blog)
- _A Better Way to Split the Cake: CPU Entitlements_: a [blog post](https://www.cloudfoundry.org/blog/better-way-split-cake-cpu-entitlements/) by [Julia Nedyalkova](https://github.com/yulianedyalkova)
- _CPU Entitlements in Cloud Foundry_: a [video tutorial](https://www.youtube.com/watch?v=vV87xmxKLeA) by [Mario Nitchev](https://github.com/mnitchev)
- _SystemDon't: Killing It Softly With Cgroups_: a [blog post](https://github.com/georgethebeatle/systemdont) by [Georgi Sabev](https://github.com/georgethebeatle)
- _The Garden Team and the Strange Case of a Connection Being Reset_: a [blog post](https://www.cloudfoundry.org/blog/the-garden-team-and-the-strange-case-of-a-connection-being-reset/) by [Danail Branekov](https://github.com/danail-branekov)

