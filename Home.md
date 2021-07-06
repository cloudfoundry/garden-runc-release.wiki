# Garden Wiki

[Garden](https://github.com/cloudfoundry/garden) is the interface used by Cloud Foundry to schedule its containers. It supports pluggable backends, but the only backend currently supported is [Guardian](https://github.com/cloudfoundry/guardian).

Garden is not actually developed at the moment, but it is maintained: the team takes care of bugs, dependency updates and security issues. You can find the team in [`#garden`](https://cloudfoundry.slack.com/archives/C033RE5D6) on the [CloudFoundry Slack](https://slack.cloudfoundry.org/).

The Garden team is currently composed by:

- [`@danail-branekov`](https://github.com/danail-branekov)
- [`@gcapizzi`](https://github.com/gcapizzi)
- [`@georgethebeatle`](https://github.com/georgethebeatle)
- [`@kieron-dev`](https://github.com/kieron-dev)
- [`@mnitchev`](https://github.com/mnitchev)

## Table of Contents

1. Learning
   1. [[Containers|Containers Resources]]
   1. Garden
      1. [[Architecture|Garden Architecture]]
      1. [[Modes|Garden Modes]]
      1. [[Peas]]
      1. [[API|Garden API]]
   1. [[GrootFS]]
1. Working on Garden
   1. [[Workstation Setup]]
   1. [[Git Repositories]] and how to commit
   1. [[Testing]]
   1. CI
      1. [[Pipeline|CI Pipeline]]
      1. [[Environments|CI Environments]]
1. Troubleshooting
   1. [[Don't panic!]]
   1. [[Creating sandbox environments for debugging]]
