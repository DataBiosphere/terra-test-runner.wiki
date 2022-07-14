# Introduction

In a nutshell, `Test Runner Framework` makes it easy for developers to write and automate test cases with simple configurations. It works with build automation tools for `Java`

* Gradle
* Maven
* sbt

* [[Test Configuration|Test Configuration]]

**Component Version Identification**

To standardize a method to render component versions for test results reporting, a `ConfigMap` generated from `terra-helmfile` will be used by TestRunner Library to obtain _MCTerra_ component versions for test results reporting. The generated `ConfigMap` contains both `chartVersion` and `appVersion` fields that defines the unique state of a service.

Under the `tools` folder of `terra-test-runner` repository, the `render-component-version.sh` script can be executed before a test run to render the latest component versions for the targeted namespace. The test runner can parse the generated `ConfigMap` with tools such as `yq` to get the versions.

QA plans to port `render-component-version.sh` to a GO template that can be used by `devOps` to Terraform the `ConfigMap`.

This will involve following investigation:
Look into using Helm charts and GO templates for the `ConfigMap` templating
For example: https://github.com/broadinstitute/terra-helm/blob/master/charts/thurloe/templates/roleBinding.yaml

Building on these, perhaps the `terra-test-runner` Kubernetes configs should be a helm chart, living in https://github.com/broadinstitute/terra-helm




