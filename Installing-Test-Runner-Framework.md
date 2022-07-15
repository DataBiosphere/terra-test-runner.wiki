`Test Runner Framework` can be installed through dependency declaration in the build tool.

The following table illustrates sample code for version `0.1.6-SNAPSHOT` of `Test Runner Framework`. Please check the Releases page for notes on updated versions.

|Build Tool|Dependency Declaration| Plugin Declaration |
|----------|----------------------|--------------------|
| Maven    | <pre>&lt;dependency&gt;<br>  &lt;groupId&gt;bio.terra&lt;/groupId&gt;<br>  &lt;artifactId&gt;terra-test-runner&lt;/artifactId&gt;<br>  &lt;version&gt;0.1.6-SNAPSHOT&lt;/version&gt;<br>  &lt;type&gt;module&lt;/type&gt;<br>&lt;/dependency&gt;</pre> | Plugin unavailable |
| Gradle  | <pre>dependencies {<br>  ext {<br>    testRunnerVersion = "0.1.6-SNAPSHOT"<br>  }<br>  implementation "bio.terra:terra-test-runner:${testRunnerVersion}"<br>}</pre> | <pre>plugins {<br>  id 'bio.terra.test-runner-plugin'<br>}</pre> |
| Sbt     | <pre>val testRunnerVersion = "0.1.6-SNAPSHOT"<br>libraryDependencies += "bio.terra" % "terra-test-runner" % testRunnerVersion</pre> | Plugin unavailable |