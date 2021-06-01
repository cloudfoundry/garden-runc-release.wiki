# Create your sandbox environment

Creating a Garden-only deployment is easy, there are few options:

# Derive an Eden deployment from an existing one:

1. Download the `clean-garden` (or whatever Eden deployment) manifest: `bosh -d <deployment name> manifest > my-manifest.yml`
1. Edit the manifest you downloaded to make it mimic the deployment you are troubleshooting, for example enable/disable certain features, set related bosh properties
1. Create the new deployment using the manifest: `bosh -d <new deployment name> create-deployment my-manifest.yml`

# Create a bosh-lite cf deployment via [lite-me-up.sh](https://github.com/cloudfoundry/garden-ci/blob/787a9178e53853bce957789bc8f942523198c9dc/directors/lite-me-up.sh), read the [guide](TODO: Link needed) on how to use it

# Create a full-blown CF `bbl` deployment via [fat-me-up.sh](https://github.com/cloudfoundry/garden-ci/blob/787a9178e53853bce957789bc8f942523198c9dc/directors/fat-me-up.sh), read the [guide](TODO: Link needed) on how to use it

# Create a local bosh-lite Garden deployment [TODO: link]
