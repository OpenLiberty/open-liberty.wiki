## DRAFT! NOT READY

----------------------------------------
## Building Open Liberty

This assumes that you have already cloned an [Open Liberty repository](Open-Liberty-Workspace). If you wish to build Open Liberty in Eclipse then follow these instructions first: [Building Open Liberty in Eclipse](Building-Open-Liberty-In-Eclipse)

------------------------------------------

1. Clone the repository to your system.

    ```git clone git@github.com:OpenLiberty/open-liberty.git```

2. Run a gradle build.

    ```cd open-liberty/dev```
    
    ```./gradlew cnf:initialize``` **You should only have to run this command on the initial setup of the repo**

    ```./gradlew assemble```

3. Run the unit or FAT tests.

   ```./gradlew test``` for unit tests
   
   ```./gradlew build.example_fat:buildandrun``` to run a [FAT project](https://github.com/OpenLiberty/open-liberty/wiki/FAT-tests)
   
   **NOTE:** ```./gradlew build``` runs assemble and test targets
   
4. Perform a local release

    ```./gradlew releaseNeeded```
    
    **NOTE:** This task releases all projects to the local releaseRepo.
    The final openliberty zip can be found in
    
    ```open-liberty\dev\cnf\release\dev\openliberty\<version>\openliberty-xxx.zip```

--------------------------------------------------
   Some common errors when running the command above:

   **Error** JVMJ9VM015W Initialization error for library j9gc28(2): Failed to instantiate heap; 2G requested. Error: Could not create the Java Virtual Machine. Error: A fatal exception has occurred. Program will exit.   
   **Solution** Open up the `open-liberty/dev/gradle.properties` file and change the `org.gradle.jvmargs=-Xmx2048M` property to `1024M`

   **ERROR** Expiring Daemon because JVM Tenured space is exhausted   
   **Solution** did you edit the gradle.properties file to reduce -Xmx2048 to 1024M ? Why would you do that? Undo it.
