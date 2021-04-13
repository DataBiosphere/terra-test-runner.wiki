Welcome to the `terra-test-runner` wiki.

**Component Version Identification**

To standardize a method to render component versions for test results reporting, a `ConfigMap` generated from `terra-helmfile` will be used by TestRunner Library to obtain _MCTerra_ component versions for test results reporting. 

Under the `tools` folder of `terra-test-runner` repository, the `render-component-version.sh` script can be executed before a test run to render the latest component versions for the targeted namespace. The test runner can parse the generated `ConfigMap` with tools such as `yq` to get the versions.

QA is also planning to port `render-component-version.sh` to a GO template that can be used by `devOps` to Terraform the `ConfigMap`.




