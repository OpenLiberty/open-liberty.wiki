## DRAFT! NOT READY

-----------------------------------
* Overview [Open Liberty Development](Open-Liberty-Development)
* Next step: [Step D: Delivery Process](Delivery-Process)

----------------------------------------
## Building Open Liberty

If you wish to build Open Liberty with Eclipse then follow these instructions: [Building Open Liberty with Eclipse](Building-Open-Liberty-With-Eclipse)

------------------------------------------

1. Clone the repository to your system.

    ```git clone git@github.com:OpenLiberty/open-liberty.git```

For more detailed instructions on setting up your clone, [see here](Workspace-Setup).

2. Add the IBM Open Liberty maven repository to your maven settings
    Add `http://public.dhe.ibm.com/ibmdl/export/pub/software/openliberty/wasliberty-open-liberty/` as a server in `$HOME/.m2/settings.xml`.

3. Run a gradle build.

    ```cd open-liberty/dev```
    
    ```./gradlew cnf:initialize```

    ```./gradlew assemble```

4. Run the unit or FAT tests.

   ```./gradlew test``` for unit tests
   
   ```./gradlew build.example_fat:buildandrun``` to run a [FAT project](https://github.com/OpenLiberty/open-liberty/wiki/FAT-tests)
   
   **NOTE:** ```./gradlew build``` runs assemble and test targets
   
5. Perform a local release

    ```./gradlew releaseNeeded```
    
    **NOTE:** This task releases all projects to the local releaseRepo.
    The final openliberty zip can be found in
    
    ```open-liberty\dev\cnf\release\dev\openliberty\<version>\openliberty-xxx.zip```

-----------------------------------
* Overview [Open Liberty Development](Open-Liberty-Development)
* Next step: [Step D: Delivery Process](Delivery-Process)
