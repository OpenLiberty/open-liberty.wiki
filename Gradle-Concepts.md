[Back to Gradle Build Documentation](Gradle-Build-Documentation)

# Projects and tasks
Everything in Gradle sits on top of two basic concepts: _projects_ and _tasks_.

Every Gradle build is made up of one or more projects. What a project represents depends on what it is that you are doing with Gradle. For example, a project might represent a library JAR or a web application. It might represent a distribution ZIP assembled from the JARs produced by other projects. A project does not necessarily represent a thing to be built. It might represent a thing to be done, such as deploying your application to staging or production environments. Don’t worry if this seems a little vague for now. Gradle’s build-by-convention support adds a more concrete definition for what a project is.

Each project is made up of one or more tasks. A task represents some atomic piece of work which a build performs. This might be compiling some classes, creating a JAR, generating Javadoc, or publishing some archives to a repository.

You run a Gradle build using the `./gradlew` command. The build looks for a file called `build.gradle` in the current directory. We call this `build.gradle` file a build script, although strictly speaking it is a build configuration script, as we will see later. The build script defines a project and its tasks.

### Tutorial
https://docs.gradle.org/current/userguide/tutorial_using_tasks.html