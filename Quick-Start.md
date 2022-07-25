The `Test Runner Framework` can be installed through dependency declaration for the following build tools. Throughout this Wiki,  `IntelliJ` IDE has been used to demonstrate the steps of creating and launching test classes. These steps will work for any compatible IDE.

* [Gradle](#gradle)
  * Setup
* Maven
* [Sbt](#sbt)
  * [Overview](#sbt-overview)
  * [Create a `test-runner` subproject](#sbt-subproject)
  * [Dependencies](#sbt-dependencies)
  * [Building a Test Class for `Sam` API `getSystemStatus`](#sbt-sample-code-1)
  * [Test Runner Resource Configurations](#test-runner-configs)
    * [Server Specification](#test-runner-server-spec)
    * [Service Account Specification](#test-runner-service-account-spec)
    * [Test Script Specification](#test-runner-test-script-spec)
    * [Test Configuration](#test-runner-test-config)
    * [Test Suite](#test-runner-test-suite)

# Gradle

# Sbt

### <a name="sbt-overview"></a>Overview

In this section, we will show you how to integrate `Test Runner Framework` with the [`Sam` service repository](https://github.com/broadinstitute/sam) to run performance tests against `BEE`. The `Sam` service repo is structured as a `Scala` project.

The build workflow [https://github.com/broadinstitute/sam/blob/develop/.github/workflows/build.yml](https://github.com/broadinstitute/sam/blob/develop/.github/workflows/build.yml) is triggered by a pull request and a new version of `Sam` client is published to `Artifactory` through the `generateAndPublishClient` job. For example, `0.1-bf9c033-SNAP` below is just a version tag published on `07-20-2022`.

  * [https://broadinstitute.jfrog.io/artifactory/libs-release-local/org/broadinstitute/dsde/workbench/sam-client_2.13/0.1-bf9c033-SNAP/](https://broadinstitute.jfrog.io/artifactory/libs-release-local/org/broadinstitute/dsde/workbench/sam-client_2.13/0.1-bf9c033-SNAP/)

New versions are published frequently. The latest version tag can be found in the `generateAndPublishClient` job log from the most recent GitHub Actions run in [https://github.com/broadinstitute/sam/actions](https://github.com/broadinstitute/sam/actions).

### <a name="sbt-subproject"></a>Create a `test-runner` subproject.

Perform the next two steps.

1. Open `IntelliJ` and clone [https://github.com/broadinstitute/sam](https://github.com/broadinstitute/sam).
1. Create a new branch.

Now open the `project/Settings.scala` file as shown below. Take note of the `artifactory` and `commonResolvers` variables. We will need them later.

!['Project Settings'](https://drive.google.com/uc?export=view&id=1EXA6J_sr63Pulju6Hq-NRBEQ_QWsgngu)

Open the `build.sbt` file, copy and paste the code below, save the changes.

```scala
val samVersion  = "0.1-bf9c033-SNAP"
val testRunnerVersion = "0.1.6-SNAPSHOT"

lazy val testRunner = project
  .in(file("test-runner"))
  .settings(
    name := "test-runner",
    resolvers ++= commonResolvers,
    libraryDependencies ++= Seq(
      "org.broadinstitute.dsde.workbench" % "sam-client_2.13" % samVersion,
      "bio.terra" % "terra-test-runner" % testRunnerVersion
    )
  )
```

The new `build.sbt` should look like this

!['New build.sbt'](https://drive.google.com/uc?export=view&id=1_k5A8vaOQLTmTlif5IyF59cqwuuMcJxF)

:warning: The `samVersion` and `testRunnerVersion` variables should be replaced by the desired values if appropriate.

<a name="sbt-reload"></a>
Reload the project. Select `View > Tool Windows > Build` to launch the `IntelliJ` Build tool window. 

!['New build.sbt'](https://drive.google.com/uc?export=view&id=1IGz9egzy2W3SlEa0TKtFsbzu0-PDvQsi)

Click the reload button (marked by the red box). Wait for syncing to finish successfully (green check next to the text `sam: finished`). The `test-runner` subproject folder should now appear in the Project Explorer. The `test-runner` subproject is largely empty at this point and does not yet have a code structure. We will start adding some code later.

:warning: If you are getting errors during the reload, then most likely you are missing some local environment variables. If you are using `bash` shell, make sure the following code is in your `~/.bash_profile`. Don't forget to run `source ~/.bash_profile` after you made the changes. The `ARTIFACTORY_USERNAME` and `ARTIFACTORY_PASSWORD` are required to download binaries from Artifactory.

```bash
VAULT_TOKEN=${1:-$(cat $HOME/.vault-token)}
DSDE_TOOLBOX_DOCKER_IMAGE=broadinstitute/dsde-toolbox:consul-0.20.0
ARTIFACTORY_ACCOUNT_PATH=secret/dsp/accts/artifactory/dsdejenkins

export ARTIFACTORY_USERNAME=$(docker run -e VAULT_TOKEN=$VAULT_TOKEN ${DSDE_TOOLBOX_DOCKER_IMAGE} \
 vault read -field username ${ARTIFACTORY_ACCOUNT_PATH})
export ARTIFACTORY_PASSWORD=$(docker run -e VAULT_TOKEN=$VAULT_TOKEN ${DSDE_TOOLBOX_DOCKER_IMAGE} \
 vault read -field password ${ARTIFACTORY_ACCOUNT_PATH})
```

### <a name="sbt-dependencies"></a>Dependencies

If you are starting out with a brand new `Scala` project, then you need the following code in `build.sbt` to be able to use `Test Runner Framework`. It is up to you to place some of these code in common project settings (see [https://github.com/broadinstitute/sam/blob/develop/project/Settings.scala](https://github.com/broadinstitute/sam/blob/develop/project/Settings.scala)). Once you save changes to `build.sbt`, reload the project as described in [here](#sbt-reload).

```scala
val artifactory_username = sys.env.get("ARTIFACTORY_USERNAME").getOrElse("")
val artifactory_password = sys.env.get("ARTIFACTORY_PASSWORD").getOrElse("")

resolvers += "artifactory-snapshots-local" at "https://broadinstitute.jfrog.io/broadinstitute/libs-snapshot-local/"
credentials += Credentials("Artifactory Realm", "broadinstitute.jfrog.io", 
  artifactory_username, artifactory_password)

val testRunnerVersion = "0.1.6-SNAPSHOT"
libraryDependencies ++= Seq("bio.terra" % "terra-test-runner" % testRunnerVersion)
```

### <a name="sbt-sample-code-1"></a>Building a Test Class for `Sam` API `getSystemStatus` (`/status` endpoint)

In the `test-runner` subproject, create a Scala class `GetSamSystemStatus.scala` as shown in the following diagram. For now, just focus on manually creating the `src/main/scala` folder structure as shown. Don't worry about the `resources` folder yet.

!['GetSamSystemStatus'](https://drive.google.com/uc?export=view&id=1-okHrJoxU5RkjZWF1upHZV7ncFpniPfM)

Please note that a proper test class must

 * reside in the `scripts.testscripts` package
 * inherit from base class `bio.terra.testrunner.runner.TestScript`
 * override and provide the necessary steps for the `userJourney` method

Here's the code snippet for `GetSamSystemStatus.scala`. The `userJourney` was intentionally designed to simulate failures on first 2 tries in order to illustrate the `Test Runner` retry logic.

<a name="test-runner-get-sam-system-status-scala"></a>
`test-runner/src/main/scala/scripts/testscripts/GetSamSystemStatus.scala`
```scala
package scripts.testscripts

import bio.terra.testrunner.runner.TestScript
import bio.terra.testrunner.runner.config.TestUserSpecification
import com.google.gson.Gson
import com.google.gson.reflect.TypeToken
import org.broadinstitute.dsde.workbench.client.sam.ApiClient
import org.broadinstitute.dsde.workbench.client.sam.api.StatusApi
import org.slf4j.LoggerFactory

import java.lang.reflect.Type
import java.util.HashMap
import java.util.List

class GetSamSystemStatus extends TestScript {
  val logger = LoggerFactory.getLogger(classOf[GetSamSystemStatus])

  var counter = ThreadLocal.withInitial[Int](() => 0)

  @throws(classOf[Exception])
  override def setup(testUsers: List[TestUserSpecification]): Unit = {
    logger.info("setup")
  }

  @throws(classOf[Exception])
  override def userJourney(testUser: TestUserSpecification): Unit = {
    val client = new ApiClient()
    client.setBasePath(this.server.samUri)
    val api = new StatusApi(client)
    counter.set(counter.get + 1)
    if (counter.get <= 2) {
      logger.info("Attempt={}", counter.get)
      throw new Exception("Service hanged")
    }
    val status = api.getSystemStatus()
    logger.info("systems: {}", status.getSystems())
    val gson = new Gson()
    val t : Type = new TypeToken[HashMap[String, HashMap[String, Boolean]]]() {}.getType()
    val systems : HashMap[String, HashMap[String, Boolean]] = gson.fromJson(api.getSystemStatus().getSystems().toString(), t)

    logger.info("Attempt={} {}", counter.get, if (status.getOk()) "passed" else "failed")
    systems.forEach {
      case(k, v) => {
        v.get("ok") match {
          case true => logger.info("System '{}' passed", k)
          case false => logger.info("System '{}' failed", k)
        }
      }
    }
    counter.set(0)
  }

  @throws(classOf[Exception])
  override def cleanup(testUsers: List[TestUserSpecification]): Unit = {
    logger.info("cleanup")
  }
}
```

### <a name="test-runner-configs"></a>Test Runner Resource Configurations

The `Test Runner Framework` consumes a number of resource configuration files each with its own `json` specification. 

 * [Server Specification](#test-runner-server-spec)
 * [Service Account Specification](#test-runner-service-account-spec)
 * [Test Script Specification](#test-runner-test-script-spec)
 * [Test Configuration](#test-runner-test-config)
 * [Test Suite](#test-runner-test-suite)


#### <a name="test-runner-server-spec"></a>Server Specification

Server specification files must reside in the `src/main/resources/servers` directory. The base URL of each application has a corresponding `json` property <code><i>service</i>Uri</code>. The supported <code><i>service</i></code> codes are <code><i>buffer, catalog, datarepo, drsHub, externalCredentialsManager, rawls, sam, workspaceManager</i></code>. 

For example, to configure the base URL of the `Sam` application in one of the `BEE` environments, we will include the <code><i>sam</i>Uri</code> property as shown in the `sam-ichang-comic-lizard-bee.json` file below. 

<a name="test-runner-server-spec-sample"></a>
`src/main/resources/servers/sam-ichang-comic-lizard-bee.json`
```json
{
  "name": "sam-ichang-comic-lizard-bee",
  "description": "Sam BEE Testing Environment",

  "samUri": "https://sam.fiab-ichang-comic-lizard.bee.envs-terra.bio",

  "deploymentScript": {},
  "testRunnerServiceAccountFile": "testrunner-sa.json",

  "skipDeployment": true,
  "skipKubernetes": true
}
```

The `name` and `description` properties are required and are used to provide some easily identifiable information. 

For now, set both `skipDeployment` and `skipKubernetes` properties to `true` since the `Sam` application has already been deployed to `BEE` and we are not modifying the deployment during test flight.

The `testRunnerServiceAccountFile` property is described in the [Service Account Specification](#test-runner-service-account-spec) section below.

#### <a name="test-runner-service-account-spec"></a>Service Account Specification

Service account specification files must reside in the `src/main/resources/serviceaccounts` directory.

The `testRunnerServiceAccountFile` property in [`sam-ichang-comic-lizard-bee.json`](#test-runner-server-spec-sample) references a service account specification file `testrunner-sa.json` with the following structure.

<a name="test-runner-service-account-spec-sample"></a>
`src/main/resources/serviceaccounts/testrunner-sa.json`
```json
{
  "name": "testrunner-perf@broad-dsde-perf.iam.gserviceaccount.com",
  "jsonKeyFilename": "testrunner-sa.json",
  "jsonKeyDirectoryPath": "test-runner/src/main/resources/rendered"
}
```

The `jsonKeyFilename` property is the name of the file that contains the `json`-formatted service account key. 

Service account keys can be placed anywhere within the project file system.

The `jsonKeyDirectoryPath` property is the path to the service account key. Relative path should only be used and is resolved through the project root directory.

The `Test Runner` service account is a Google Service Account for carrying out the following responsibilities  

 * uploading test results to Cloud Storage
 * modifying application deployment

For now, we will put a placeholder file `testrunner-sa.json` under `test-runner/src/main/resources/rendered` directory since we are going to skip uploading test results and since `skipDeployment` and `skipKubernetes` were both set to `true`.

<a name="test-runner-sa-placeholder"></a>
`test-runner/src/main/resources/rendered/testrunner-sa.json`
```json
{}
```

#### <a name="test-runner-test-script-spec"></a>Test Script Specification

Test Script Specification allows the following properties to be set for individual test class. These properties could potentially be used for benchmarking and tuning purposes.

 * `numberOfUserJourneyThreadsToRun` - total number of user journey threads to execute
 * `userJourneyThreadPoolSize` - allocated thread pool size for concurrent user journey threads (between 1 and `numberOfUserJourneyThreadsToRun`)
 * `expectedTimeForEachUnit` - quoted strings of `java.util.concurrent.TimeUnit` enums: `"DAYS", "HOURS", "MICROSECONDS", "MILLISECONDS", "MINUTES", "NANOSECONDS", "SECONDS"`
 * `expectedTimeForEach` - the max duration the thread pool will last (roughly `numberOfUserJourneyThreadsToRun` * `expectedTimeForEach`) in units of `expectedTimeForEachUnit`

Please refer to the [Test Configuration](#test-runner-test-config) section for more details on test script specification.

#### <a name="test-runner-test-config"></a>Test Configuration

Test Configuration files must be placed under the `src/main/resources/configs` directory or its subdirectory. 

A test configuration represents a test scenario consisting of a collection of test script specifications (see [Test Script Specification](#test-runner-test-script-spec) section). In addition, the test configuration references the server specification file that contains service URLs (see [Server Specification](#test-runner-server-spec) section).

The test configuration file below has been configured (`serverSpecificationFile` property) with server specification file [`sam-ichang-comic-lizard-bee.json`](#test-runner-server-spec-sample). 

<a name="test-runner-test-config-sample"></a>
`test-runner/src/main/resources/configs/perf/GetSamSystemStatus.json`
```json
{
  "name": "GetSamSystemStatus",
  "description": "Call the Sam getSystemStatus multiple times. No authentication required.",
  "serverSpecificationFile": "sam-ichang-comic-lizard-bee.json",
  "kubernetes": {},
  "application": {},
  "testScripts": [
    {
      "name": "GetSamSystemStatus",
      "numberOfUserJourneyThreadsToRun": 10,
      "userJourneyThreadPoolSize": 2,
      "expectedTimeForEach": 5,
      "expectedTimeForEachUnit": "SECONDS"
    }
  ],
  "testUserFiles": []
}
```

The `testScripts` property contains a single test script specification referencing the name of the test class [`GetSamSystemStatus`](#test-runner-get-sam-system-status-scala) (`name` property) under the `scripts/testscripts` directory. It directs `Test Runner` to schedule 10 `GetSamSystemStatus::userJourney` threads with a concurrency of 2. The corresponding thread pool will last roughly 50 seconds maximum.

The `name` and `description` properties of the test configuration are used to identify the test scenario.

The `kubernetes` and `application` properties provide cluster url and application deployment metadata to `Test Runner`. They are set to `{}` since no application deployment will be modified.

User credentials are referenced by `testUserFiles` property. It is set to `[]` because `GetSamSystemStatus` does not require authentication. Later we will add another test scenario that requires user authentication.

#### <a name="test-runner-test-suite"></a>Test Suite

Test Suite files must be placed under the `src/main/resources/suites` directory or its subdirectory.

A test suite represents a collection of test configurations. The `serverSpecificationFile` properties in test configurations are overwritten by the `serverSpecificationFile` property of their test suite. 

The test suite file `[FullPerf.json](#test-runner-test-suite-sample)` below defines [`sam-ichang-comic-lizard-bee.json`](#test-runner-server-spec-sample) as the master server specification. The `testConfigurationFiles` property references the path of the test configuration files (relative to `src/main/resources/configs`) to be included in the test suite.

<a name="test-runner-test-suite-sample"></a>
`test-runner/src/main/resources/suites/perf/FullPerf.json`
```json
{
  "name": "FullPerf",
  "description": "All perf tests",
  "serverSpecificationFile": "sam-ichang-comic-lizard-bee.json",
  "testConfigurationFiles": [
    "perf/GetSamSystemStatus.json"
  ]
}
```

### Summary

The following table illustrates sample code for version `0.1.6-SNAPSHOT` of `Test Runner Framework`. The Releases section has the details on all available versions.

|Build Tool|Dependency Declaration| Plugin Declaration |
|----------|----------------------|--------------------|
| Maven    | <pre>&lt;dependency&gt;<br>  &lt;groupId&gt;bio.terra&lt;/groupId&gt;<br>  &lt;artifactId&gt;terra-test-runner&lt;/artifactId&gt;<br>  &lt;version&gt;0.1.6-SNAPSHOT&lt;/version&gt;<br>&lt;/dependency&gt;</pre> | Plugin unavailable |
| Gradle  | <pre>dependencies {<br>  ext {<br>    testRunnerVersion = "0.1.6-SNAPSHOT"<br>  }<br>  implementation "bio.terra:terra-test-runner:${testRunnerVersion}"<br>}</pre> | <pre>plugins {<br>  id 'bio.terra.test-runner-plugin'<br>}</pre> |
| Sbt     | <pre>val testRunnerVersion = "0.1.6-SNAPSHOT"<br>libraryDependencies += "bio.terra" % "terra-test-runner" % testRunnerVersion</pre> | Plugin unavailable |

The `Test Runner Framework` contains a `Gradle Plugin` implementation to provide a succinct way of launching useful tasks when using `Gradle` build tool CLI. Plugins for other build tools will be available in the future. The `Test Runner Framework Plugin` supports the following tasks

| Task Name | Description | Gradle | Maven | Sbt |
|-----------|-------------|--------|-------|-----|
| PrintHelp | Output available task list to console | <pre>./gralew printHelp</pre> | <pre>mvn compile exec:java -Dexec.mainClass="bio.terra.testrunner.common.commands.PrintHelp"</pre> | <pre>sbt runMain bio.terra.testrunner.common.commands.PrintHelp</pre> |
| RunTest   | Launch Test Runner | <pre>./gradlew runTest --args="suites/FullIntegration.json /tmp" --scan</pre> | <pre>mvn compile exec:java -Dexec.mainClass="bio.terra.testrunner.common.commands.RunTest" -Dexec.args="suites/FullIntegration.json /tmp"</pre> | <pre>sbt runMain bio.terra.testrunner.common.commands.RunTest "suites/FullIntegration.json" "/tmp"</pre> |
| UploadResults | Upload test results to GCS bucket | <pre>./gradlew uploadResults --args="CompressDirectoryToTerraKernelK8S.json /tmp" --scan</pre> | <pre>mvn compile exec:java -Dexec.mainClass="bio.terra.testrunner.common.commands.UploadResults" -Dexec.args="CompressDirectoryToTerraKernelK8S.json /tmp"</pre> | <pre>sbt runMain bio.terra.testrunner.common.commands.UploadResults "CompressDirectoryToTerraKernelK8S.json" "/tmp"</pre> |


