[Back to Gradle Build Documentation](Gradle-Build-Documentation)

# DRAFT

> Why do we use BND to load in the Gradle projects rather than Gradle itself?

Like Gradle provides a Java plugin for Java projects to define common tasks, Bnd maintains a plugin that configures those existing Java tasks and adds additional tasks that are configured by properties in bnd.bnd files. The Bnd plugin handles configuring dependencies between projects that are defined using the `-buildpath` instruction in bnd.bnd files.

> How does the reimplmentation of our build in Gradle differ from the previous implementation? Are we doing anything in a significantly different manner than we did before now?

The most significant difference is that before we passed the Eclipse .classpath as an argument to a Bnd Ant task to build bundles. Now we use the Bnd plugin to manage configuring a task that has details about the classpath.

> What is the overall flow of work through the Gradle build? E.g. compile all projects before packgaing them vs compiling and packaging each project in turn, etc.

Each project runs in turn, with all the tasks `assemble` depends on being run first (compiling, packaging jars, copying files to build.image), then once all projects finish that `buildfat` runs (same as above for FAT projects and zipping autoFVT buckets), then images are generated and artifacts are published into the repository by running `publish` and `release` tasks.

> How do we lock down dependencies on versioned resources in Artifactory? 

We control dependencies by limiting upload permissions and by keeping strict rules on how users and admins interact with Artifactory. A user uploading new versions of artifacts to Artifactory will need to use the [Artifactory Uploader](https://rosie.rtp.raleigh.ibm.com:9443/uploader/) tool.

> What mechanism is used in Gradle to allow retries, etc?



> How dependent are projects from each other? E.g. how difficult is it to move a project into a different repo?

The Gradle build process is functionally close between Open Liberty and WebSphere, so as long as projects are building in one, they could be built in either. All the dependencies of projects we want to move into a different repo must be either in that repo or accessible via an artifact repository from that repo and need to move at the same time. There is a utility task in `cnf/deps.gradle` called that prints all the dependencies of each project in the workspace.

> Do we have a wiki page giving troubleshooting instructions/hints?

Not yet. Good suggestion.

> Do we have a wiki page listing those with expertise to contact in case of issues? 

Not yet. Good suggestion.

> What best practices are we following with our Gradle scripts?

I try to stick close to how the Gradle project is structuring their builds and also keep an eye on the Bnd project to see how they configure the workspace with the Bnd plugin. All our build scripts are stored in a single directory named `wlp-gradle`. All the Bnd workspace configuration is in a single directory named `cnf`.

> How much of the Gradleization is complete? Can we recap the future planned Gradleization work? E.g. will launching/running tests be Gradleized?



> What are the entry points for our automated Gradle build?

Gradle execution is wrapped by a macrodef. Using that macrodef, the build into a few different calls.
https://github.ibm.com/was-liberty/rtc-build-launcher/blob/integration/BuildLauncher/build-liberty-laos-ghe.xml

1. cnf:initialize
2. assemble
3. buildfat
4. release
5. test
6. audit

> How much parallelization is there currently in the Gradle build? 

The only tasks we do not parallelize yet are those for building FATs and packaging images. Every other task that can be parallelized is. I don't know how much time savings we get from parallelizing without analyzing a Build Scan, which is one of our future goals.

> Any advice/tricks for reading/understanding/debugging the Gradle log/build. Are these also documented in a wiki?

Not yet. Will need to expand on this in more details. Good suggestion.

> What features of Gradle are we using to exploit in the future?

Gradle provides two features, Task Configuration Avoidance and Build Scans, that we aren't yet using and we would like to benefit from any new function if it's worth the effort to implement.

Task Configuration Avoidance
https://docs.gradle.org/current/userguide/task_configuration_avoidance.html

Build Scans
https://docs.gradle.com/build-scan-plugin/