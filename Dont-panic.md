Don't panic, it's fine
======================

This document provides tips on troubleshooting Garden in the unlikely event that it does not work as expected.

# dontpanic
Your best friend in troubleshooting Garden is the `dontpanic` report. `dontpanic` is a Garden inhouse tool to gather various diagnostic information and pack it into an archive. The reporter is expected to run the tool and share the report alongside a reasonable description of the problem with Garden developers for further investigation.

## Show me the code
https://github.com/cloudfoundry/dontpanic

## What's in it for me?
Lot's of useful stuff, mostly the output of various commands executed on the diego cell. Refer to the `dontpanic` [README](https://github.com/cloudfoundry/dontpanic/blob/master/README.md) for more information, or just [look at the code](https://github.com/cloudfoundry/dontpanic/blob/ca31e079e9ce45724d73e49fab1cb549fa247d7e/main.go#L41-L93) to see the commands it runs.

## How to get it?
`dontpanic` ships as a [package](https://github.com/cloudfoundry/garden-runc-release/tree/develop/packages/dontpanic) within the `garden-runc-release` which means that the binary would be available on every diego cell running garden 1.17.1+. In the unlikely event that you are troubleshooting previous Garden, you could download the binary from the `dontpanic` [release page](https://github.com/cloudfoundry/dontpanic/releases)

**NOTE**: As of writing this document, the latest `dontpanic` release might be a bit outdated, you may consider releasing a new version. There is no CI pipeline for that, you would have to that manually.

## How does it work?
1. The reporter logs onto the diego cell (via ssh), see how to ssh on a diego cell [**TODO**: link needed]
1. The reporter switches to `root` via running `sudo su -`
1. The reporter runs `/var/vcap/packages/dontpanic/bin/dontpanic` and relaxes until the `dontpanic` is done. Once it is done, it prints the location to the the produced report (it is produced in the `/var/vcap/data/tmp` directory)
1. The reporter shares the report with the Garden team. The reporter might want to copy the report via `bosh scp` to their machine in order to make sharing easier.
1. The Garden team looks at the report, figures out what is wrong and saves the day.

Sometimes it might be useful to see what is Garden up to at the moment of running the `dontpanic` report. If so, the reporter could supply the `--sigquit` flag to the `dontpanic` binary - this would SIGQUIT the Guardian server (`gdn`) process which would make gdn dump its goroutines stack into the Garden error log.

**WARNING** The `--sigquit` flag would terminate the Guardian server!

**Note1** `dontpanic` collects Garden logs, `monit` logs, kernel logs, various data from the `/proc` filesystem. We do not expect this data to contain any secrets (such as passwords or certificates) but it is advisable the reporter to double check that.

**Note2** The report archive might be big so sharing it might ivolve some sort of a shared cloud storage.

## How do I use it
Once you get a `dontpanic` report you should have all the troubleshooting details you need. If that is not the case, consider enhancing `dontpanic`.

Here is a sample algorithm you can follow
* Usually you would start with `monit summary` to figure out whether all jobs are running
* If Garden is not running, have  a look at its logs (in the `garden` directory in the report). If the `gdn` process is crashing, its error logs should contain clues
* Have a look at the configuration files (the `config` directory). Do the options there make sense?
* Are there errors in the Garden logs?
* Look at the process tree:
  * Is the `gdn` process (the Guardian) server alive? If not, look into Garden error logs for clues.
  * Are there any `dadoo` or `containerd-shim` processes that have no children? Such processes could indicate that a container exited without the shim noticing
* Look at the running containers (`garden-containers.log`) - aren't there too much of them?
* Look at disk usage (`df.log`) - could the cell be running out of disk space?


## TODO: Reproducing it locally
litemeup
gaol
bosh-inject-tools
coming up with a GAT test
