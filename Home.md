# Introduction

In a nutshell, `Test Runner Framework` makes it easy for developers to write and automate test cases with simple configurations. It is a common test framework that works well with build automation tools for `Java`

* Gradle
* Maven
* sbt

Many tasks in `Test Runner Framework` are automated to save developers' time. 

* Collection of test results and their visualization in [Test Runner Dashboard](https://trdash.dsp-eng-tools.broadinstitute.org/).
* Collecting build statistics (commits, dependencies, versions).
* Collecting CI/CD pipelines info (workflows, job runs).

The framework supports by a list of test types that are referred to as

* Integration
* Performance
* Resiliency

The independent release test types and their definitions are still evolving. The goal of `Test Runner Framework` is to meet the requirements of all test types.

# Developers Guide

* [[Installing Test Runner Framework|Installing Test Runner Framework]]

* [[Test Configuration|Test Configuration]]

**Component Version Identification**

To standardize a method to render component versions for test results reporting, a `ConfigMap` generated from `terra-helmfile` will be used by TestRunner Library to obtain _MCTerra_ component versions for test results reporting. The generated `ConfigMap` contains both `chartVersion` and `appVersion` fields that defines the unique state of a service.

Under the `tools` folder of `terra-test-runner` repository, the `render-component-version.sh` script can be executed before a test run to render the latest component versions for the targeted namespace. The test runner can parse the generated `ConfigMap` with tools such as `yq` to get the versions.

QA plans to port `render-component-version.sh` to a GO template that can be used by `devOps` to Terraform the `ConfigMap`.

This will involve following investigation:
Look into using Helm charts and GO templates for the `ConfigMap` templating
For example: https://github.com/broadinstitute/terra-helm/blob/master/charts/thurloe/templates/roleBinding.yaml

Building on these, perhaps the `terra-test-runner` Kubernetes configs should be a helm chart, living in https://github.com/broadinstitute/terra-helm




