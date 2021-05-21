# Dependabot
[Github's built in Dependabot tool](https://docs.github.com/en/code-security/supply-chain-security/keeping-your-dependencies-updated-automatically) scans through pom.xml files to find dependencies. When it identifies that a new version of a dependency is available, it automatically generates a PR (labeled `dependencies`). Although Open Liberty does not use pom.xml files to manage our dependencies, we do generate one for just this purpose: [dev/cnf/dependabot/check_this_in_if_it_changes/pom.xml](https://github.com/OpenLiberty/open-liberty/blob/integration/dev/cnf/dependabot/check_this_in_if_it_changes/pom.xml).

Here is the list of resulting PRs: [Open PRs labeled "dependencies"](https://github.com/OpenLiberty/open-liberty/pulls?q=is%3Apr+is%3Aopen+label%3Adependencies)

There are some instances where Dependabot cannot create a PR for an update, and it must be done so manually (for example, conflicting dependencies prevent Dependabot from moving up to a non-vulnerable version of a dependency).

Because the pom.xml file was generated, we can not simply merge Dependabot's PRs ... instead we need to look at each PR that has been opened and make an informed decision about what updates to make. Each update needs to be considered and implemented individually.'

# Guidelines for Working with Dependabot PRs
There are two types of dependency updates that Dependabot creates:
1. ### "Version update" - created for outdated dependencies 
   * Whenever possible, you should update to the latest version of a dependency.
      * Shipped/runtime dependencies are more important than test or build ones
      * Major version upgrades are more likely to contain functional/breaking changes … but they are also more likely to contain fixes to significant bugs
    * Where we use multiple versions of the same dependency, please consider trying to cut that down to just one or two.
      * It may be that creating a common bundle for the dependency is the right thing to do
      * This is an opportunity to move _runtime_ dependencies to the “Build From Source” repo if not already there.
https://github.ibm.com/websphere/WS-CD-Open/wiki/Build-From-Source---Process-for-Managing-OSS-dependencies
    * If you are working on fixing one of the PRs, please assign it to yourself so that we don’t duplicate effort (by default, they're assigned to @cbridgha and @tevans78).
   * If you're unable to update to the latest version, or must remain on a particular version then document why [here](https://github.ibm.com/websphere/WS-CD-Open/wiki/Dependencies-Remaining-on-Older-Versions) and dismiss/close the PR.
2. ### "Security update" - created for dependencies with known vulnerabilities.
   * For these, you **MUST UPDATE** the dependency and you must do so by following the [SEC/INT process](https://github.ibm.com/websphere/WS-CD-Open/wiki/SEC-INT-issues-in-Open-Liberty).
   * Only an admin of a repo (or org) will be able to see the Dependabot Alert which provides the CVE/sec vul details, which means you're unlikely to see these directly in the open-liberty repo.  Dependabot will still open a PR, but it won't have any CVE/sec vul information in it, and instead it will look just like a regular "Version update" Dependabot PR. Therefore, in most cases it's likely that an org/repo admin will reach out to you regarding security updates.
   * Note: Since you're the admin of your fork of open-liberty, you will be able to see the security alerts in your fork if you have Dependabot security updates enabled.
      * In general, there is no need to report any Dependabot security alerts that you see in your fork, as the [admins of open-liberty](https://github.com/orgs/OpenLiberty/teams/admin/members) would have already been aware of them.  However, if the alert is for code that you (or your teammate) have delivered to your fork and you intend to push it to `integration` branch, in which case you must resolve the issue before delivering the PR to `integration`.


# Guidelines (delete)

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
