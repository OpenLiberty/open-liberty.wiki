# DRAFT! NOT READY
-----------------------------------
# Welcome to the Open Liberty Development Start page!

This page was created to get a new user setup for developing Open Liberty. Open Liberty is licensed under EPL v-1.0.

**If you have questions or need help** as you go through this process you can seek help at
1. [Open Liberty group.io](https://groups.io/g/openliberty)
2. [OpenLibertyIO on Twitter](https://twitter.com/OpenLibertyIO)
3. [open-liberty tag on stackoverflow](https://stackoverflow.com/questions/tagged/open-liberty)

-----------------------------------
## Contributing to Open Liberty
The Open Liberty community welcomes contributions at all levels but before doing so it is important to check out the **[Contributor Guidelines](https://github.com/OpenLiberty/open-liberty/blob/integration/CONTRIBUTING.md)**. In particular, if you are contributing code changes via a pull request, you must signoff on the Contributor License Agreement.

-----------------------------------
## Step A: [Install and setup the required software](Open-Liberty-Development-Tools)

[Installing Bnd Tools for your eclipse workspace](http://bndtools.org/installation.html)

Since your eclipse workspace will be rather large, it is necessary to increase the max heap size.  You can do this in the $ECLIPSE_INSTALL_HOME/eclipse.ini file. <br>
For OpenLiberty eclipse use at least: `-Xmx2048m`<br>

-----------------------------------
## Step B: [Setting up the open-liberty git repository and Eclipse workspace](Open-Liberty-Workspace)
-----------------------------------
## Step C: [Building Open Liberty](Building-Open-Liberty)
-----------------------------------
## Step D: [The Development Delivery Process](Open-Liberty-Delivery-Process)

After the completing the setup for the required software and for the git repositories and associated workspace above, you should be setup and ready to do development work.  From here you should proceed to the [Delivery Process](Open-Liberty-Delivery-Process) page to create a branch, change code, perform builds, and create a pull request.