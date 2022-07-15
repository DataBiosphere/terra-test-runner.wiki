The `Test Runner Framework` can be installed through dependency declaration in the build tool

|Build Tool|Dependency Declaration| Plugin Declaration |
|----------|----------------------|--------------------|
| Maven    | <pre>&lt;dependency&gt;<br>  &lt;groupId&gt;bio.terra&lt;/groupId&gt;<br>  &lt;artifactId&gt;terra-test-runner&lt;/artifactId&gt;<br>  &lt;version&gt;0.1.6-SNAPSHOT&lt;/version&gt;<br>  &lt;type&gt;module&lt;/type&gt;<br>&lt;/dependency&gt;</pre> | <pre>plugins {<br>  id 'bio.terra.test-runner-plugin' version '0.1.6-SNAPSHOT'<br>}</pre> |
| Gradle  | <pre>compile(group: 'bio.terra', name: 'terra-test-runner', version: '0.1.6-SNAPSHOT', ext: 'module')</pre> | |
| Sbt     | <pre>libraryDependencies += "bio.terra" % "terra-test-runner" % "0.1.6-SNAPSHOT"</pre> | |