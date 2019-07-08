[Back to Gradle Build Documentation](Gradle-Build-Documentation)

## Gradle CLI Options

### Debugging Options
```
-?                      - Shows a help message
-h                      - Shows a help message
--help                  - Shows a help message

-v                      - Prints Gradle version info
--version               - Prints Gradle version info

-S                      - Print out the full (very verbose) stacktrace
--full-stacktrace       - Print out the full (very verbose) stacktrace

-s                      - Print out the stacktrace also for user exceptions
--stacktrace            - Print out the stacktrace also for user exceptions

--scan                  - Create a build scan
--no-scan               - Do not create a build scan

-Dorg.gradle.debug=true - Debug Gradle client (non-Daemon) process. Gradle will wait for you to attach a debugger at
`localhost:5005` by default.

-Dorg.gradle.daemon.debug=true  - Debug Gradle Daemon process.
```

### Performance options
```
--build-cache           - Enables the Gradle build cache
--no-build-cache        - Do not use the Gradle build cache
--configure-on-demand   - Only relevant projects are configured
--no-configure-on-demand  - Disables configuration on demand
--max-workers           - Set the maximum number of workers that Gradle may use
--parallel              - Build projects in parallel
--no-parallel           - Disables parallel execution to build projects
--priority              - Set priority for Gradle worker processes (low normal)
--profile               - Profile build time and create report
--scan                  - Create a build scan
--no-scan               - Do not create a build scan
```

### Gradle daemon options
```
--daemon                - Use the Gradle Daemon
--no-daemon             - Do not use the Gradle Daemon
--status                - Print Gradle Daemon status
--stop                  - Stop all Gradle Daemons
-Dorg.gradle.daemon.idletimeout=(number of milliseconds)  - Gradle Daemon will stop itself after this number of milliseconds of idle time. Default is 10800000
(3 hours).
```

### Logging options
```
-Dorg.gradle.logging.level=(quiet,warn,lifecycle,info,debug)
-q                      - Log errors only
--quiet                 - Log errors only
-w                      - Log warnings and errors only
--warn                  - Log warnings and errors only
-i                      - Set log level to INFO
--info                  - Set log level to INFO
-d                      - Log at the debug level
--debug                 - Log at the debug level

-Dorg.gradle.console=(auto,plain,rich,verbose)
--console=(auto,plain,rich,verbose)

-Dorg.gradle.warning.mode=(all,none,summary)
--warning-mode=(all,none,summary)
```

### Execution options
```
-u                      - Do not search parent directories for a settings.gradle
--continue              - Continues task execution after a task failure
-t                      - Continuous mode. Automatically re-run build after changes
--continuous            - Continuous mode. Automatically re-run build after changes
-x                      - Specify a task to be excluded
--exclude-task          - Specify a task to be excluded
--include-build         - Run the build as a composite, including the specified build
--offline               - Build without accessing network resources
--refresh-dependencies  - Refresh the state of dependencies
-m                      - Runs the build with all task actions disabled
--dry-run               - Runs the build with all task actions disabled
--write-locks           - Persists dependency resolution for locked configurations
--update-locks          - Perform a partial update of the dependency lock
-a                      - Do not rebuild project dependencies
--no-rebuild            - Do not rebuild project dependencies
--recompile-scripts     - Forces scripts to be recompiled, bypassing caching
--rerun-tasks           - Specifies that any task optimization is ignored
```

### Environment options
```
-b                      - Specifies the build file
--build-file            - Specifies the build file
-c                      - Specifies the settings file
--settings-file         - Specifies the settings file
-g                      - Specifies the Gradle user home directory
--gradle-user-home      - Specifies the Gradle user home directory
-p                      - Specifies the start directory for Gradle
--project-dir           - Specifies the start directory for Gradle
--project-cache-dir     - Specifies the project-specific cache directory
-D                      - Set a system property
--system-prop           - Set a system property
-I                      - Specifies an initialization script
--init-script           - Specifies an initialization script
-P                      - Sets a project property of the root project
--project-prop          - Sets a project property of the root project
-Dorg.gradle.jvmargs    - Set JVM arguments.
-Dorg.gradle.java.home  - Set JDK home dir.
```