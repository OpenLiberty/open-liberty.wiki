## Overview

The majority of OpenLiberty tests are Functional Acceptance Tests (FAT).  A FAT test project ends in `_fat` and executes tests with a running OpenLiberty image.  This differs from Unit tests because Unit tests do not execute on a running OpenLiberty image.

The example FAT project is `build.example_fat` and can be used as a minimalistic reference point for writing new FATs.

## FAT Project Layout

```
- com.ibm.ws.my_fat/
  - fat/src/            # Root folder for test client side
    - com/ibm/ws/my/
      - FATSuite.java   # Entry point of the FAT.  Lists one or more test classes via '@SuiteClasses'
      - MyTest.java     # Test class containing a group of tests.  Server and app lifecycle is controlled here.
  - test-applications/  # Root folder for all test applications
    - myApp/            # Folder name indicates name of application (by convention)
      - resources/      # Optional: Static resources such as web.xml are included here for 'myApp'
      - src/            # Java code for 'myApp' goes here
  - publish/            # Root folder for non-java resources
    - files/            # Files needed by test client go here.  Such as alternate server.xml configurations
    - servers/          # Root folder for OpenLiberty servers
      - myServer/       # Folder representing a server.  This folder gets copied to ${wlp.install.dir} at runtime
        - server.xml    # Server configuration for 'myServer'
  - build/              # All generated output goes here
    - libs/autoFVT/     # Root folder for a single execution of FAT output
      - output/         # Root folder for server output
      - results/        # Root folder for test client output
        - junit.html/   # Contains JUnit-style test results which can be viewed in a web browser
        - output.txt    # Log file for test client (i.e. fat/src/ classes)
  - bnd.bnd             # Describes source folders and compile-time build dependencies
  - build.gradle        # Build file.  Must include "apply from: '../cnf/gradle/scripts/fat.gradle'"
```

## How to run an existing FAT

**To run a FAT, you must have `ant` on your `$PATH`.**<br>
To test this, you can run the command `which ant`.  If ant is not on your path, you can [download ant here](https://ant.apache.org/bindownload.cgi) and then add `export PATH=$ANT_HOME/bin:$PATH` to your ~/.bashrc.  After adding ant to your path, run `./gradlew --stop` to stop the Gradle daemon so that it can be started with the updated `$PATH`.

### To run an entire FAT, use the command:
```
./gradlew <fat_project_name>:buildandrun
```
For example:
```
./gradlew build.example_fat:buildandrun
```

The `buildandrun` task will build and run the FAT.  If you are not making changes to the FAT and just want to re-run the FAT without rebuilding it, you can use the `runfat` task instead.

### To run only a single test class in a FAT, use the command:
```
./gradlew <fat_project_name>:buildandrun -Dfat.test.class.name=<fully_qualified_java_test_class>
```
For example:
```
./gradlew build.example_fat:buildandrun -Dfat.test.class.name=com.ibm.ws.example.SimpleTest
```

## Overview of how a FAT test runs

When a FAT runs there are two or more JVMs in use:
 - A test-client side JVM which manages server lifecycle, deploys apps, and drives individual test cases on the server side
 - An OpenLiberty server with zero or more test apps running on it.

1. Build packages everything needed to run the FAT into an autoFVT.zip archive
1. On an automated build, the autoFVT.zip for each FAT is built on the parent build machine.  Then the autoFVT.zip archives are distributed evenly among about a dozen child build engines where they will be extracted and run.  This allows us to pack about 36 hours of FAT tests into about 3 hours.
1. Build unzips autoFVT.zip and starts a JUnit process with the class named `FATSuite` as the entry point.  Each test class in the `@SuiteClasses` will be run in sequence.
1. Test class runs
1. Test class `@BeforeClass` runs.  Typically applications are deployed to server and then server is started here.
1. Test client runs each test case in class in sequence.  Typically each test case is a single HTTP GET.  For example `GET http://localhost:8010/myApp/MyTestServlet?testMethod=myTest`  
1. Test application receives HTTP GET request via a Servlet.  For example, inside `MyTestServlet.doGet()` the `testMethod` parameter is checked, and reflection is used to invoke a method indicated by the parameter value, so `MyTestSevlet.myTest()` is invoked.  
1. If the test case passes, the test servlet prints a well-known success message string to the HTTPServletResponse.  If the test case fails, the test servlet does not print the success message, and instead dumps the stack trace of the failure to the HTTPServletResponse.  
1. Test client reads HTTPServletResponse.  If response contains well-known success message, the test passes.  If the success message is missing, fail the test case with the HTTPServletResponse content as the failure message.
1. Test class `@AfterClass` runs.  Typically server is stopped here.  When server is stopped, the server logs are copied from `${wlp.install.dir}` into `build/libs/autoFVT/output/servers/<server_name>-<stop_timestamp>`

## Using the fattest.simplicity infrastructure

The FAT test infrastructure is housed in the `fattest.simplicity` project.  This contains all of the junit extensions and extra bells and whistles available to FAT projects.

### Enabling the simplicity infrastructure

To get most of the custom value-adds of the simplicity infrastructure, test classes must indicate `@RunWith(FATRunner.class)` on the test class.  For example:
```java
@RunWith(FATRunner.class)
public class SimpleTest { /* ... */ }
```

### Using LibertyServer

The `LibertyServer` class gives the test client a POJO representation of an OpenLiberty server.  The easiest way to obtain an object instance is with the `@Server("<server_name>")` annotation.  With this object, you can do things like start and stop a server.

An example usage typically looks like:
```java
@RunWith(FATRunner.class)
public class MyFATTest {

  @Server("MyServer")
  public static LibertyServer server;

  @BeforeClass
  public static void setup() throws Exception {
    server.startServer();
  }

  @AfterClass
  public static void tearDown() throws Exception {
    server.stopServer();
  }

}
```

### Building and deploying test applications with ShrinkWrap

Typically FATs build application artifacts at FAT runtime using an open source library called ShrinkWrap, and then export the artifacts to disk.  The ShrinkWrap API is quite flexible and can build many different types of archives including: .zip .jar .war .ear .rar

The official ShrinkWrap javadoc can be found here: [ShrinkWrap API 1.2.3 API](https://repository.jboss.org/nexus/content/repositories/unzip/org/jboss/shrinkwrap/shrinkwrap-api/1.2.3/shrinkwrap-api-1.2.3-javadoc.jar-unzip/index.html)

The ShrinkWrap API can get a little verbose, so we have a `ShrinkHelper` class to make conventional operations more concise.  A few useful ones are:

- `ShrinkHelper.defaultApp(LibertyServer s, String appName, String... packages)`<br> Builds an artifact named `<appName>.war` which includes resources from `test-applications/<appName>/resources/` and the specified java packages.  Also exports the .war to the indicated LibertyServer's `${server.config.dir}/apps/` directory.
- `ShrinkHelper.defaultDropinApp(LibertyServer s, String appName, String... packages)`<br>  The same thing as `ShrinkHelper#defaultApp` except it exports the .war to the `${server.config.dir}/dropins/`, which means no server.xml configuration is needed for the application.
- `ShrinkHelper.buildDefaultApp(String appName, String... packages)`<br> The same thing as `ShrinkHelper#defaultApp` except the archive is **not** exported to disk anywhere.
- `ShrinkHelper.exportAppToServer(LibertyServer s, Archive<?> a)`<br> Exports the archive to disk in the `${server.config.dir}/apps/` directory. The name of the exported file will be `a.getName()`.
- `ShrinkHelper.exportToServer(LibertyServer s, String path, Archive<?> a)`<br>  Same thing as `ShrinkHelper#exportAppToServer` except you can indicate a `path` to export the archive at (relative to `${server.config.dir}` of the indicated server).
- `ShrinkHelper.addDirectory(Archive<?> a, String path)`<br> Adds a directory (and all sub-dirs) to the indicated archive.

### Common test client side utilties

- The `FATServletClient` class provides various static helper methods for invoking HTTP GET requests on a LibertyServer.
- Extending the `FATServletClient` class will also give BEGIN/END logging for each test case

### Common server side utilities

- If the `componentTest-1.0` feature is enabled in server.xml, then JUnit will be made available to test applications.  This is useful for being able to do server-side assertions.
- If the `componentTest-1.0` feature is enabled in server.xml, the `FATServlet` class is made available to test applications.  This class contains boiler-plate HttpServelt code for invoking test methods.