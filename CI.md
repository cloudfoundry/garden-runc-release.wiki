# CI pipeline and Environments

## Councourse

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

### Show me some yaml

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
in the `ci` directory in the root of the repository. Here is a list of of them:

- [garden-runc-release](https://github.com/cloudfoundry/garden-runc-release/tree/develop/ci)
- [grootfs](https://github.com/cloudfoundry/grootfs/tree/master/ci)
- [garden](https://github.com/cloudfoundry/garden/tree/master/ci)
- [groot](https://github.com/cloudfoundry/groot/tree/master/ci)
- [garden-performance-acceptance-tests](https://github.com/cloudfoundry/garden-performance-acceptance-tests/tree/master/ci)
- [idmapper](https://github.com/cloudfoundry/idmapper/tree/master/ci)
- [cpu-entitlement-plugin](https://github.com/cloudfoundry/cpu-entitlement-plugin/tree/master/ci)

For example the [guardian job](), which runs test for guardian has its [task definition]() and [script]() in garden-runc-release.

- where the concourse pipeline definitions live
- explanation on how it's structured
- explain where to find tasks and example

#### The garden-ci docker image

TODO: explain what this image is and how to bump something in it

#### Applying your changes

TODO: how to reconfigure the pipeline (you also need lastpass)

### Deploying and ugrading

TODO:

- where the bosh deployment lives
- how to deploy concourse
- steps on how to upgrade concourse version

## The _main_ pipeline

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

- **groot** - runs groot tests for both linux and windows (also has a periodic). It is separate since it is not a part of garden-runc-release

- **cpu-entitlements-plugin** - runs tests for the cpu-entitlement-plugin

There is only one other pipeline: the garden-godoc. Since Garden is a client
ment as the main way for users to interact with us, it needs to have its godocs
refreshed whenever we make a change.

### Flakes

TODO: explain flakes and flake-hunter

## Enviroments

### eden environments

TODO:

- direnv allow and the need for lastpass
- list the different environment flavours
- adding a new environemnt (for example how we added the bionic one)
- if you need a one off environment on eden consult the other wiki page

### cf deployments

TODO: what cf envrironments we have and how to target them
