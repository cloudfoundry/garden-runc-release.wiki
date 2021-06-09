# Councourse

For our CI pipeline we've chosen Concourse. In their own words Concourse is a
"pipeline-based continuous thing-doer". If you're unfamilliar, it lets you
define pipelines using yaml, which are comprised of _resources_ and _jobs_ that
act on those resources. Resources can be anything from git repositories to
docker images and s3 buckets. Jobs are a series of steps, like getting or
uploading a resource, or running a generic shell script, and everything is run
inside a container and can run them on both linux and windows. In fact,
Concourse actually uses Garden to run these containers. For more information,
please have a look at the [docs](https://concourse-ci.org/docs.html) and the
[examples](https://concourse-ci.org/examples.html) pages.

On the Garden team, we manage our own concourse deployment using BOSH and you
can look at the Dasboard over at
[garden.ci.cf-app.com](https://garden.ci.cf-app.com/).

## Show me some yaml

Like we mentioned, Concourse uses yaml to define a pipeline and our yaml
definitions can be found on the
[garden-ci](https://github.com/cloudfoundry/garden-ci) GitHub repository. It
contains the pipeline definition as well as the all the BOSH deployments of
Garden that the pipeline uses to run tests against. The yaml is under the ci
directory and has the following structure:

```
ci/
├── pipelines/ -> defininitions for pipelines
    ├── common -> resources or jobs used in more than one pipeline
    ├── garden-godoc -> definitions for the garden-godoc pipeline
    ├── main -> definitions for the main pipeline
├── scripts/ -> scripts used by tasks
├── tasks/ -> task yaml definitions
├── vars/ -> yaml files containing [variables](https://concourse-ci.org/vars.html) when reconfiguring the pipeline
```

Additionally the structure of the a pipiline directory (like ci/pipelines/main)
can be found
[here](https://github.com/cloudfoundry/garden-ci#the-concourse-config)

The tasks and scripts directories do not contain all of the tasks definitions
that the pipelines use. Other repositories contain task and script definitions
in the `ci` directory in the root of the repository. Here is a list of them:

- [garden-runc-release](https://github.com/cloudfoundry/garden-runc-release/tree/develop/ci)
- [grootfs](https://github.com/cloudfoundry/grootfs/tree/master/ci)
- [garden](https://github.com/cloudfoundry/garden/tree/master/ci)
- [groot](https://github.com/cloudfoundry/groot/tree/master/ci)
- [garden-performance-acceptance-tests](https://github.com/cloudfoundry/garden-performance-acceptance-tests/tree/master/ci)
- [idmapper](https://github.com/cloudfoundry/idmapper/tree/master/ci)
- [cpu-entitlement-plugin](https://github.com/cloudfoundry/cpu-entitlement-plugin/tree/master/ci)

For example the [guardian job](https://garden.ci.cf-app.com/teams/main/pipelines/main/jobs/guardian/builds),
which runs test for guardian has its
[task definition](https://github.com/cloudfoundry/garden-runc-release/blob/develop/ci/tasks/guardian.yml)
and [script](https://github.com/cloudfoundry/garden-runc-release/blob/develop/ci/scripts/guardian)
in garden-runc-release.

## The Concourse CLI

If you want to make changes to any of those task definitions and test them
locally before pushing them and run them in the web ui you can use `fly` - the
Concourse cli. You can download `fly` from the homepage of Concourse or form
their [release page](https://github.com/concourse/concourse/releases) on
github. Here is how to run the aforementioned guardiand task:

```
fly -t garden-ci execute -c "$HOME/workspace/garden-runc-release/ci/tasks/guardian.yml" -i gr-release-develop="$HOME/workspace/garden-runc-release"
```

You have to provide all inputs declared in the task yaml, some of which might
be outputs of other tasks. For more information, please check out the fly [help
page](https://concourse-ci.org/fly.html)

### The garden-ci docker image

All concourse jobs in Garden CI run on top the [cfgarden/garden-ci](https://github.com/cloudfoundry/garden-dockerfiles/blob/master/garden-ci/Dockerfile) docker image.
This image contains all dependencies of our tests and the scripts used to run them. If you need to add something in that image, please do the following:

1. modify the garden-ci Dockerfile and build a new version of the image by
   running `make garden-ci`
1. tag the image with the dessired new version (check the latest version
   [here](https://github.com/cloudfoundry/garden-ci/blob/master/ci/pipelines/common/ci-image.yml#L6)
1. push the new version of the image
1. change the version of
   [the concourse resource](https://github.com/cloudfoundry/garden-ci/blob/master/ci/pipelines/common/ci-image.yml#L6)
   and reconfigure the pipeline
1. run `garden-runc-release/scripts/test` -a to make sure nothing is broken
   (repeat steps above if it is)

### Applying your changes

To apply your changes to the pipeline you simply need to run the
[scripts/reconfigure-pipeline](https://github.com/cloudfoundry/garden-ci/blob/master/scripts/reconfigure-pipeline)
in the garden-ci repository. Note that you need LastPass access to the garden
shared vault in order to do this. Also keep in mind that in order to change
tasks or scripts you need to push to the repository containing them.

## Upgrading

To upgrade the concourse version checkout the desired version tag in the
[concourse-bosh-deployment submodule](https://github.com/cloudfoundry/garden-ci/tree/master/modules).
Then just run the [deploy script](https://github.com/cloudfoundry/garden-ci/tree/master/directors/eden/deployments/concourse/deploy.sh)
on the bosh deployment in eden. If you run into problems check out this
[wiki page](https://github.com/cloudfoundry/garden-wiki/wiki/Upgrading-Concourse)
for some troubleshooting suggestions.

# The _main_ pipeline

The main pipeline has several groups (tabs) which do different things. They are:

- **gating** - this is the the part of the pipeline that gets triggered after a
  push to garden-runc release, so make sure everything goes green after
  committing a new change. It will run all the tests for individual components
  like guardian and garden. If those pass it will create a release candidate
  and deploy this version with different features enabled. See
  [below](#eden-environments) for a list of these environments.

- **non-gating** - these are a collection of jobs that do various things, most
  notably run benchmarks against a CF deployment (how much time does it take to
  do a `cf push` and `cf scale`), upload new releases of stemcells

- **periodics** - the periodics are the same tests that run against the
  different garden environments in the gating pipeline. They run every 40
  minutes and are there so they can catch [flakes](#flakes)

- **release** - running the `garden-runc-shipit` will create a new release on
  GitHub, upload the new bosh release to bosh.io and advance the `master`
  branch. Similarly, running `cpu-entitlement-plugin-shipit` will release the
  cpu-entitlement-plugin.

- **dependachore** - deploys [dependachore](https://github.com/masters-of-cats/dependachore) a
  [Google Cloud Function](https://firebase.google.com/docs/functions/functions-and-firebase)
  that moves the dependabot PR stories generated in the
  [Garden tracker](https://www.pivotaltracker.com/n/projects/1158420) to their own
  section in the icebox and converts them to chores.

- **groot** - runs groot tests for both linux and windows (also has a
  periodic). It is separate since it is not a part of garden-runc-release

- **cpu-entitlements-plugin** - runs tests for the cpu-entitlement-plugin

There is only one other pipeline: the garden-godoc. Since Garden is a client
ment as the main way for users to interact with us, it needs to have its godocs
refreshed whenever we make a change.

## Releasing Garden

TODO: releasing garden

## Flakes

Given the amount of tests running in our pipeline it often happens that a couple of tests
would faild sporadically. We call this a snowflake or just flake for short. Sometimes these
flakes indicate problems in the code, but more often are test problems or simply instabilities
of the environments. We tend to ignore problems that occur just once or twice or are related toj
external factors (e.g. docker hub is down), but if a problem persists we look into it in order
to make our code and tests more stable.

But how do you know if a test failure is a one-off or a regular flake? We have built a
tool to search for particular test failures in the Concourse history. It is called
[flake-hunter](https://github.com/masters-of-cats/concourse-flake-hunter). Here is how
you use it:

```
concourse-flake-hunter -c https://garden.ci.cf-app.com/ -n main search <regexp>
```

The tool will keep listing matching build failures until you Ctrl+c or the history is
exhausted. This way you can determine how a flake behaves over time.

For more information on our experiences with flakes, check out this
[blog post](https://medium.com/@teddyking/the-night-is-dark-and-full-of-flakes-29c529404c3c)
by one of Garden's former team members

## Hanging tests

Another nasty type of test failure is when a test hangs indefinitley. This is
hard to spot, since it appears the same as any other running job, but it blocks
the pipeline. In order to spot these problems we are running all
[garden-runc-release tests](./Testing.md#running-garden-runc-release-tests)
with a tool called
[slowmobius](https://github.com/cloudfoundry/garden-runc-release/blob/develop/ci/helpers/slowmobius).
Slowmobius wathes the tests and if they take too long fails the job and posts
to slack. The timeout as well as the slowmobius slack icon can be configured
[here](https://github.com/cloudfoundry/garden-ci/blob/2e6898f943fc1fdec1f37f80c8d7d2f0769495e2/ci/vars/gcp.yml#L16-L18).
The pipeline needs to be reloaded for the changes to take effect.

# Enviroments

Like we said earlier, tests in our CI run against live garden bosh deployments with different ops files (flavours) enabled. We also have full CF deployments. Here is a list of these deployments:

## Eden Environments

Garden deployments in the gating group in CI are all deployed on a director named `eden`. In order to target the `Eden` director and list the deployed environments do the following:

1. navigate to `garden-ci/directors/eden`
1. execute `direnv allow` to init the environment (you need to be logged on to LastPass)
1. bosh deployments

Here is a short description of each one:

| Name                       | Description                                                                                                                                                                                                                       |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **baobab**                 | This is a garen deployment with default properties that we run the periodic performance tests suite (GPATS) against. It is redeployed daily. Tests are run once a day and results are posted in the `garden-ci` channel in slack. |
| **clean-garden**           | This is another deployment with default properties. We run the acceptance tests (GATS) against it on each commit in garden-runc-release                                                                                           |
| **ci-boshlite**            | This is a lite deployment of the [bosh director](https://github.com/cloudfoundry/bosh-deployment). We are running our GATS agains the garden server in that deployment to make sure it works fine.                                |
| **ci-boshlite-latest-grr** | Same as above, but we are using the latest release candidate built by our pipeline                                                                                                                                                |
| **concourse**              | This is concourse itself. It is deployed on Eden.                                                                                                                                                                                 |
| **containerd-garden**      | deployed with CONTAINERD_ENABLED=true. See [[Garden Modes]]                                                                                                                                                                       |
| **cputhrottle-garden**     | deployed with experimental_cpu_throttling enabled. See [[CPU Entitlements]] (TODO: link)                                                                                                                                          |
| **jackalberry-garden**     | a clean garden deployment used to run the [garden-integration-tests/performance suite](https://github.com/cloudfoundry/garden-integration-tests/tree/master/performance)                                                          |
| **nerdful-garden**         | deployed with CONTAINERD_ENABLED=true and CONTAINERD_FOR_PROCESSES_ENABLED=true. See [[Garden-Modes]]                                                                                                                             |
| **performance-garden**     | a clean garden deployment used to run the [garden-performance-acceptance-tests](https://github.com/cloudfoundry/garden-performance-acceptance-tests)                                                                              |
| **rootless-garden**        | a garden deployment with experimental_rootless_mode enabled                                                                                                                                                                       |
| **treehouse-garden**       | a windows garden deployment                                                                                                                                                                                                       |

If you want to create a new garden deployment on eden, the easiest way is to
get the `clean-garden` manifest, edit it until it fits your needs and deploy it
under a different name.

```
cd "$HOME/workspace/garden-ci/directors/eden"
direnv allow # put director connection details in the env
bosh -d clean-garden manifest > new-garden-env.yml
# edit manifest
bosh -d new-garden-env deploy new-garden-env.yml
```

## CF Deployments

Given that Garden is the container engine of Cloud Foundry, at some point it is
natural to want to spin up a full cf deployment for testing, though we tend to
be quite conservative about that, because CF is a biggie and its acceptance
test suite (the [CATS](https://github.com/cloudfoundry/cf-acceptance-tests)) is
quite flaky and out of the expertise and control of the Garden team. Anyway, we
have a
[script](https://github.com/cloudfoundry/garden-ci/blob/2e6898f943fc1fdec1f37f80c8d7d2f0769495e2/directors/lite-me-up.sh#L2)
to do just that. It is as simple as running `lite-me-up.sh create <env-name>`.
When it runs to completion the script will produce a directory called
`<env-name>` that you should commit and push to github, so that you can destroy
the envrironment when you no longer need it by running `lite-me-up.sh destoy <env-name>`.

As the name suggests the lite-me-up script will deploy CF on a bosh lite
director. Each deployment has its own direcotr, and you can find some that we
have been keepiong around if you look in the [directors
dir](https://github.com/cloudfoundry/garden-ci/tree/master/directors), right
next to the Eden director. These are being deployed and periodically recreated
in the non-gating section of the main pipeline. Then some tests are being run
against them. Let's introduce each one in short.

| Name             | Description                                                                                                                                                                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **mel-b**        | This is meant to be a cf deployment with a "spicy" garden config. It has experimental features like cpu throttling, containerd for processes and direct grootfs io turned on, the idea being that those are not widely deployed in production, hence not widely tested. |
| **sleepygary**   | This one is used for benchmarking app creation time on a standard cf deployment.                                                                                                                                                                                        |
| **croptopmorty** | This one has OCI mode turned on and is used for running the same app creation benchmarks in order to show that OCI mode is (hopefully) more efficient.                                                                                                                  |

## Wavefron monitoring

TODO
