Tests in our CI run against live garden bosh deployments with different ops files (flavours) enabled. We also have full CF deployments. Here is a list of these deployments:

# Eden Environments

Garden deployments in the gating group in CI are all deployed on a director named `eden`. In order to target the `Eden` director and list the deployed environments do the following:

1. navigate to `garden-ci/directors/eden`
1. execute `direnv allow` to init the environment (you need to be logged on to LastPass)
1. `bosh deployments`

Here is a short description of each one:

| Name                       | Description                                                                                                                                                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **baobab**                 | This is a garden deployment with default properties that we run the periodic performance tests suite (GPATS) against. It is redeployed daily. Tests are run once a day and results are posted in the `garden-ci` channel in slack. |
| **clean-garden**           | This is another deployment with default properties. We run the acceptance tests (GATS) against it on each commit in garden-runc-release                                                                                            |
| **ci-boshlite**            | This is a lite deployment of the [bosh director](https://github.com/cloudfoundry/bosh-deployment). We are running our GATS agains the garden server in that deployment to make sure it works fine.                                 |
| **ci-boshlite-latest-grr** | Same as above, but we are using the latest release candidate built by our pipeline                                                                                                                                                 |
| **concourse**              | This is concourse itself. It is deployed on Eden.                                                                                                                                                                                  |
| **containerd-garden**      | deployed with CONTAINERD_ENABLED=true. See [[Garden Modes]]                                                                                                                                                                        |
| **cputhrottle-garden**     | deployed with experimental_cpu_throttling enabled. See [[CPU Entitlements]] (TODO: link)                                                                                                                                           |
| **jackalberry-garden**     | a clean garden deployment used to run the [garden-integration-tests/performance suite](https://github.com/cloudfoundry/garden-integration-tests/tree/master/performance)                                                           |
| **nerdful-garden**         | deployed with CONTAINERD_ENABLED=true and CONTAINERD_FOR_PROCESSES_ENABLED=true. See [[Garden-Modes]]                                                                                                                              |
| **performance-garden**     | a clean garden deployment used to run the [garden-performance-acceptance-tests](https://github.com/cloudfoundry/garden-performance-acceptance-tests)                                                                               |
| **rootless-garden**        | a garden deployment with experimental_rootless_mode enabled                                                                                                                                                                        |
| **treehouse-garden**       | a windows garden deployment                                                                                                                                                                                                        |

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

# CF Deployments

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

| Name             | Description                                                                                                                                                                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **mel-b**        | This is meant to be a cf deployment with a "spicy" garden config. It has experimental features like cpu throttling, containerd for processes and direct IO in grootfs turned on, the idea being that those are not widely deployed in production, hence not widely tested. |
| **sleepygary**   | This one is used for benchmarking app creation time on a standard cf deployment.                                                                                                                                                                                           |
| **croptopmorty** | This one has OCI mode turned on and is used for running the same app creation benchmarks in order to show that OCI mode is (hopefully) more efficient.                                                                                                                     |

# Wavefront

[Wavefront](https://longboard.wavefront.com) is a dashboard frontend which we use to monitor the health and performance of our test deployments. Its graphs are useful to detect abnormal behaviour, the performance impact of a change, etc.

## Emitting Metrics Data to Wavefront

Wavefront dashboards are highly customisable and passive and it is up to its users to make sure they are feeded with data. Our test deployments are configured to emit three "flavours" of data: system health (load, disk usage, etc.), Garden server data (such as number of goroutines), performance date. As these flavours are quite different, we have implemented different approaches to implement them.

### System Health

System helath data is collected from the output of various commands being run on the host. As system health is an ongoing thing, we use a cron job on every deployment VM to periodically (every hour) collect the health data and send it to Wavefront.

The definition of the cron job is contained in the very deployment manifest (feel free to have a look at e.g. `containerd-garden`). The cron job is created by the [os-conf release](https://github.com/cloudfoundry/os-conf-release)'s `pre-start-script` bosh job - it creates the cron job file `/etc/cron.hourly/wavefront-metrics`. Upon every run, the job creates a metrics file that is posted onto the `/report` endpoint of the [Wavefront REST API](https://code.vmware.com/apis/714/wavefront-rest), the so called `Direct ingestion`, thus emitting multiple values in a single shot.

### Garden Server Data

The Garden server has a special debug endpoint `/debug/vars` which provides Garden related data such as number of goroutines in the server process. VMs emit that data to Wavefront via the `metrics-adapter` bosh job, defined in the [vantablackbox release](https://github.com/masters-of-cats/vantablackbox-release).

The `metrics-adapter` [occasionally](https://github.com/masters-of-cats/vantablackbox-release/blob/116cc8af9f255bdf437a81e2791ba07a9a4ec133/jobs/metrics-adapter/templates/bin/metrics-adapter_ctl.erb#L25-L33) collects the Garden server data and [emits it](https://github.com/masters-of-cats/vantablackbox-release/blob/116cc8af9f255bdf437a81e2791ba07a9a4ec133/src/metrics-adapter/metrics_adapter.go#L88) to the the [wavefront-proxy](https://github.com/wavefrontHQ/wavefront-proxy) that runs within the [`wavefront-proxy`](https://github.com/wavefrontHQ/cloud-foundry-release/blob/master/proxy-bosh-release/jobs/wavefront_proxy/spec) bosh job.

### Performance data

Emitting performance data is built into the [performance tests](https://github.com/cloudfoundry/garden-integration-tests/tree/master/performance). They [send](https://github.com/cloudfoundry/garden-integration-tests/blob/53a897497d6b85b37389cbe8e5065b4720f31435/performance/performance_test.go#L51-L52) the performance data to Wavefront via the wavefront proxy (see above)

Container creation time is sent by the the garden performance acceptance tests as well via a [special Ginkgo reporter](https://github.com/cloudfoundry/garden-performance-acceptance-tests/blob/36780b252cdcd6d5630539ea5a9fea077f36e976/garden_performance_acceptance_tests_suite_test.go#L107-L108)

## The Dashboards

### Deployment System Health

The [Deployment System Health dashboard](<https://longboard.wavefront.com/dashboards/Test-Dynamic-Var#_v01(g:(d:7200,ls:!t,s:1623317420,w:'2h'))>) provides an overview on all test deployments. The dashboard can display the data for either a single deployment, or all the deployments.

### Garden CI Monitor

The [Garden CI Monitor dashboard](<https://longboard.wavefront.com/dashboards/Garden-CI-Monitor#_v01(g:(d:7200,ls:!t,s:1623317559))>) is configured to display aggregated metrics that are important to the Garden project as a whole. For example, it displays the `container creation time` metric from the performance tests. In the past we have seen the metric to increase significantly after pushing a change and that made us aware that the change introduced has a significant performance impact.

The dashboard also displays important CI vitals such as concourse DB usage. In order to ensure smooth concourse DB migration during concourse version bumps it is advisable that the DB disk usage is below 50%.
