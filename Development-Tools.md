## DRAFT! NOT READY
-----------------------------------
* Overview [Open Liberty Development](Open-Liberty-Development)
* Next step: [Step B: Setting up the Open Liberty git repository](Workspace-Setup)
-----------------------------------
## Install and setup the required software

* Step 1 : [Install Git runtime (and optionally a Git UI Client)](#step-1--install-git-runtime-and-optionally-a-git-ui-client)
* Step 2 : [Install Java 8](#step-2--install-java-8)
* Step 3 : [Optional - Download and install Eclipse with and Bnd Tools](#step-3--optional-download-and-install-eclipse-with-bnd-tools)
* Step 4 : [Optional - SSH exchange instructions for GitHub](#step-4--optional-ssh-exchange-instructions-for-github)
* Step 5 : [Optional - Setup eGit SSH inside of Eclipse](#step-5--optional-setup-egit-ssh-inside-of-eclipse)
* Step 6 : [Optional - Install ZenHub](#step-6--optional-install-zenhub)
-----------------------------------
#### Step 1 : Install Git runtime (and optionally a Git UI Client)
* [Download](https://git-scm.com/downloads) and install Git.  Execute the file you downloaded, and accept the defaults.
* [Download](https://git-lfs.github.com/) and install Git Large File Storage (LFS).
* Optionally, you can install a Git UI Client, but this step is 100% optional, and not needed if you plan on using Eclipse.  Here is a list of [Git UI Clients](https://git-scm.com/downloads/guis).
* **Windows users performance tip:**  Always start any git client including the git bash shell with "Run as Administrator"
* Configure your user name and email address.

   `$ git config --global user.name "John Doe"`

   `$ git config --global user.email johndoe@us.ibm.com`
* If you don't want to use "vi" editor when writing up the description for your commits, point git to your favorite text editor:

   `$ git config --global core.editor 'c:/utility/emacs-24.3/bin/emacs.exe'`

-----------------------------------

#### Step 2 : Install Java 8
Java 8 is the minimum version required to build Open Liberty. Popular choices are:
    - [The IBM SDK](https://developer.ibm.com/javasdk/downloads/sdk8/)
    - [OpenJDK](http://openjdk.java.net/)
    - [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

For Windows, you can also download an Eclipse bundle which includes the IBM SDK:
    - [IBM Development Package for Eclipse](https://developer.ibm.com/javasdk/downloads/eclipse/)

Once installed, ensure that the JDK is on your PATH.

-----------------------------------
#### Step 3 : Optional - Download and install Eclipse with Bnd Tools 
To start developing Open Liberty contributors must download the Eclipse IDE for Java Developers and the Bnd Tools plugin for eclipse.  It is recommended to download Eclipse 4.6 (Neon) **or higher** which also includes the eGIT plugin.  Detailed installation instructions along with Java JRE/JDK requirements can be found at this link [Eclipse/Installation](http://wiki.eclipse.org/Eclipse/Installation):

1. [Download and install Eclipse Neon](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon3)
2. [Install Bnd Tools for your eclipse workspace](http://bndtools.org/installation.html)
3. Configure [Eclipse to use the JVM](http://wiki.eclipse.org/Eclipse.ini).
4. **Windows users performance tip:**  Same as above, always start the eclipse client with "Run as Administrator"

**Eclipse workspace directory:** Eclipse will prompt you to select a workspace directory at some point (typically before starting for the first time). Your Eclipse workspace can theoretically be created just about anywhere, however it is recommended that the Eclipse workspace directory is kept separate from your local git repository.

-----------------------------------
#### Step 4 : Optional - Install ZenHub
[Install ZenHub](https://www.zenhub.com/).
ZenHub allows for viewing GitHub Issues on a task (aka kanban) board, and creation of Epic Issues.
-----------------------------------
#### Step 5 : Optional - SSH exchange instructions for GitHub
For an existing key do the following:
* Check for [Existing SSH keys](https://help.github.com/articles/checking-for-existing-ssh-keys/).
* Add your existing SSH key to your GitHub account via [these instructions](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

For a new SSH key do the following:
* Complete the steps under [Generate a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key) to generate your key.
* Complete the steps under [Adding your SSH key to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent) to add your key.

**NOTE**: All **git** commands which touch the network (fetch, push, pull) use SSH authentication. Ensure that you've started your SSH agent:

```eval "$(ssh-agent -s)"```
-----------------------------------
#### Step 6 : Optional - Setup eGit SSH inside of Eclipse
 
* Inside of Eclipse navigate to Window -> Preferences -> General -> Network Connections -> SSH2.
* On the General tab, ensure that the "SSH2 home" setting is pointing to the location where your key is stored.
* On the Key Management tab, click the "Load Existing Key" button and select the id_rsa file (or other file if you've named your key differently than the default).
* Enter your passphrase when prompted.
* Optionally, you can enter your passphrase on the Key Management tab to reduce prompts for entering it manually.
* Click OK to complete the configuration.
------------------------------------------
* Overview [Open Liberty Development](Open-Liberty-Development)
* Next step: [Step B: Setting up the Open Liberty git repository and Eclipse workspace](Workspace-Setup)