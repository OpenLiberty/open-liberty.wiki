# Dependabot
Github's built in Dependabot tool scans through pom.xml files to find dependencies. When it identifies that a new version of a dependency is available, it automatically generates a PR (labeled `dependencies`). Although Open Liberty does not use pom.xml files to manage our dependencies, we do generate one for just this purpose: [dev/cnf/dependabot/check_this_in_if_it_changes/pom.xml](https://github.com/OpenLiberty/open-liberty/blob/integration/dev/cnf/dependabot/check_this_in_if_it_changes/pom.xml).

Here is the list of resulting PRs: [Open PRs labeled "dependencies"](https://github.com/OpenLiberty/open-liberty/pulls?q=is%3Apr+is%3Aopen+label%3Adependencies)

Because the pom.xml file was generated, we can not simply merge Dependabot's PRs ... instead we need to look at each PR that has been opened and make an informed decision about what updates to make. Each update needs to be considered and implemented individually.

# Guidelines

* Whenever possible, you should update to the latest version of a dependency. 
* If there is a security vulnerability that we're vulnerable to, then you MUST update and follow the SEC/INT process[link].
* If you're unable to update to the latest version, or must remain on a particular version then [something... feel like this should be documented somewhere] and dismiss/close the PR.
* Shipped/runtime dependencies are more important than test or build ones
* If you identify that there are CVEs fixed by the update, please follow the standard process for CVEs
* If an update can be made without affecting any functionality then we should proactively do it (better to pick up fixes before it becomes a problem)
* Major version upgrades are more likely to contain functional/breaking changes … but they are also more likely to contain fixes to significant bugs
* Where we use multiple versions of the same dependency, please consider trying to cut that down to just one or two.
* It may be that creating a common bundle for the dependency is the right thing to do
* If you are working on fixing one of the PRs, please assign it to yourself so that we don’t duplicate effort (they’re all currently assigned to @cbridgha and myself).
* This is an opportunity to move _runtime_ dependencies to the “Build From Source” repo if not already there.
https://github.ibm.com/websphere/WS-CD-Open/wiki/Build-From-Source---Process-for-Managing-OSS-dependencies
* Whatever the outcome, please close out the dependabot PRs using the commands and options listed and comment to say why

# Examples of using the common bundle projects
in your dependencies in your bnd files:
* io.openliberty.org.apache.commons.logging;version=latest, \
in your gradle files:
* project(':com.ibm.ws.org.apache.commons.io'),

# Dependabot commands to close the PRs
#### Note: All the commands below, and more, are available in every PR description that Dependabot opens under the 'Dependabot commands and options' twisty. 
* `@dependabot close` will close this PR and stop Dependabot recreating it. You can achieve the same result by closing it manually
* `@dependabot ignore this major version` will close this PR and stop Dependabot creating any more for this major version (unless you reopen the PR or upgrade to it yourself)
* `@dependabot ignore this minor version` will close this PR and stop Dependabot creating any more for this minor version (unless you reopen the PR or upgrade to it yourself)
* `@dependabot ignore this dependency` will close this PR and stop Dependabot creating any more for this dependency (unless you reopen the PR or upgrade to it yourself) 
* Note: you don't have to remember these commands, and more, are available in each PR that dependabot opens under the 'Dependabot commands and options' twisty. 
