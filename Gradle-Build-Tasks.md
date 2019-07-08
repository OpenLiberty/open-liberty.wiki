[Back to Gradle Build Documentation](Gradle-Build-Documentation)

# DRAFT

## Legend

<dl>
  <dt>[project:]taskName - TaskType</dt>
  <dd>Depends on: List of tasks this task depends on</dd>
  <dd>Description of this task.</dd>
</dl>

## Development Tasks
Tasks are listed roughly in order of execution time.

<dl>
  <dt>cnf:initialize</dt>
  <dd>Depends on: cleanRepos, copyMavenLibs, and updatePluginClasses</dd>
  <dd>Aggregate task that deletes "cnf/release", "cnf/release.mvn", "cnf/local", and "cnf/local.mvn", copies several libraries into "cnf/mavenlibs", and builds "wlp-bndPlugins" into "cnf/bndplugins/classes" and refreshes the bnd Project instances.</dd>
  <dd>This must be run once after a clone, clean, or checking out a new branch.</dd>
</dl>

### Java Plugin
![Figure 1. Java plugin - tasks](https://docs.gradle.org/current/userguide/img/javaPluginTasks.png)
_Figure 1. Java plugin - tasks_

<dl>
  <dt>compileJava - JavaCompile</dt>
  <dd>Depends on: All tasks which contribute to the compilation classpath, including jar tasks from projects that are on the classpath via project dependencies</dd>
  <dd>Compiles production Java source files using the JDK compiler.</dd>
</dl>

<dl>
  <dt>jar - Jar</dt>
  <dd>Depends on: classes</dd>
  <dd>Assembles the production JAR file, based on the classes and resources attached to the main source set.</dd>
</dl>

<dl>
  <dt>javadoc - Javadoc</dt>
  <dd>Depends on: classes</dd>
  <dd>Generates API documentation for the production Java source using Javadoc.</dd>
</dl>

<dl>
  <dt>compileTestJava - JavaCompile</dt>
  <dd>Depends on: classes, and all tasks that contribute to the test compilation classpath</dd>
  <dd>Compiles test Java source files using the JDK compiler.</dd>
</dl>

<dl>
  <dt>test - Test</dt>
  <dd>Depends on: testClasses, and all tasks which produce the test runtime classpath</dd>
  <dd>Runs the unit tests using JUnit or TestNG.</dd>
</dl>

<dl>
  <dt>testReport - TestReport</dt>
  <dd>Depends on: test tasks of all subprojects included in the build</dd>
  <dd>Generates an HTML test report from the results of one or more Test tasks.</dd>
</dl>

<dl>
  <dt>testResults</dt>
  <dd>Depends on: testReport, and test tasks of all subprojects</dd>
  <dd>Aggregate task to create a test report for all subprojects.</dd>
</dl>

<dl>
  <dt>assemble</dt>
  <dd>Depends on: jar, and all other tasks that create artifacts attached to the archives configuration</dd>
  <dd>Aggregate task that assembles all the archives in the project. This task is added by the Base Plugin — which the Java Plugin applies automatically.</dd>
</dl>

### Jacoco plugin

<dl>
  <dt>jacocoTestReport - JacocoReport</dt>
  <dd>Depends on: test</dd>
  <dd>Task to generate HTML, Xml and CSV reports of Jacoco coverage data.</dd>
</dl>

### OSSIndex plugin

<dl>
  <dt>audit</dt>
  <dd>Audits a gradle project using the OSS Index REST API v3 to identify known vulnerabilities in its dependencies.</dd>
</dl>

### Maven Publish plugin

<dl>
  <dt>publish</dt>
  <dd>Depends on: All publishPubNamePublicationToRepoNameRepository tasks</dd>
  <dd>An aggregate task that publishes all defined publications to all defined repositories. It does not include copying publications to the local Maven cache.</dd>
</dl>

### biz.aQute.bnd plugin

<dl>
  <dt>release</dt>
  <dd>Depends on: jar, and all other tasks that create artifacts attached to the archives configuration</dd>
  <dd>Releases the project's bundles to the -releaserepo, if one is configured for the project.</dd>
</dl>

<dl>
  <dt>releaseNeeded</dt>
  <dd>Depends on: jar, and all other tasks that create artifacts attached to the archives configuration</dd>
  <dd>Releases the project and all projects it depends on.</dd>
</dl>

<dl>
  <dt>bndproperties</dt>
  <dd>Display the Bnd properties of the project.</dd>
</dl>

### Custom tasks

<dl>
  <dt>cleanFat - Delete</dt>
  <dd>Deletes the build/autoFVT directory of a project.</dd>
</dl>

<dl>
  <dt>buildfat</dt>
  <dd>Depends on: cleanFat, assemble, build, zipProjectFVT</dd>
  <dd>Aggregate task that deletes the build/autoFVT directory of a project, assembles, builds, and creates a zip of the project's autoFVT bucket.</dd>
</dl>

<dl>
  <dt>runfat - Exec</dt>
  <dd>Depends on: cleanBeforeRun</dd>
  <dd>Aggregate task that assembles all the archives in the project. This task is added by the Base Plugin — which the Java Plugin applies automatically.</dd>
</dl>

<dl>
  <dt>buildandrun</dt>
  <dd>Depends on: buildfat, runfat</dd>
  <dd>Aggregate task that runs builds and runs a FAT.</dd>
</dl>

## Internal tasks

### cnf tasks

copyMavenLibs - Copy
updatePluginClasses - Copy
cleanRepos - Delete

everythingElseHasBeenReleased
createGradleBootstrap
createESALists
createGeneratedReplacementProjects
index - Index
createIndex
zipGradleBootstrap - Zip
libertyReleaseVersions
printProjectDependencies
checkForUpdates
updateArtifact

### NLS tasks

globalize
copyPiiFiles - Copy
verifyBundleNLS

### Assemble tasks

publishWLPJars - Copy

apiSpiJavadoc - Javadoc
zipJavadoc - Zip
publishJavadoc - Copy

publishToolScripts - Copy
publishToolJars - Copy

publishSchemaResources - Copy
publishPlatformManifests - Copy
publishPlatformFiles - Copy
publishTemplates - Copy

publishBinScripts - Copy
publishClientScripts - Copy

publishLibNative - Copy

### FAT tasks

cleanBeforeRun - Delete
addRequiredLibraries - Copy
addDerby - Copy
copyFeatureBundles
autoFVT
zipAutoFVT - Zip
zipProjectFVT - Zip

### build.image tasks

copyPropertiesToBuildImage - Copy
copyReadmeToBuildImage - Copy
copyLicenseToBuildImage - Copy
copySwidTagToBuildImage - Copy
packageOpenLiberty - PackageLibertyWithFeatures
packageOpenLibertyKernel - PackageLibertyWithFeatures
packageOpenLibertyWebProfile8 - PackageLibertyWithFeatures
packageOpenLibertyJavaee8 - PackageLibertyWithFeatures
packageOpenLibertyMicroProfile2 - PackageLibertyWithFeatures
packageOpenLibertyMicroProfile3 - PackageLibertyWithFeatures
zipOpenLiberty - Zip
zipOpenLibertyKernel - Zip
zipOpenLibertyWebProfile8 - Zip
zipOpenLibertyJavaee8 - Zip
zipOpenLibertyMicroProfile2 - Zip
zipOpenLibertyMicroProfile3 - Zip
zipOpenLibertyAll - Zip
createOLRuntimePoms
zipOpenLibertyMaven - Zip
zipTestReport - Zip
createJSONForPublicArtifacts
gatherTestResults
copyOpenLiberty - Copy
updateSpecTemplate - Copy
updateChangelogTemplate - Copy
updateBuildPackageScriptTemplate - Copy
updateRulesTemplate - Copy
buildOsNativePackages - Exec

## Helper Tasks
```
help
tasks [--all]
wrapper
properties
model
```