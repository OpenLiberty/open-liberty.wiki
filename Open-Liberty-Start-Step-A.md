## DRAFT! NOT READY

* Overview [Open Liberty Start](OpenLiberty-Start)
* Next step: [Step B: Setting up the Open Liberty git repository and Eclipse workspace](OpenLiberty-Start-Step-B)

## Step A: Install and setup the required software

* Step 1 : [Install Git runtime (and optionally a Git UI Client)](#step-1--install-git-runtime-and-optionally-a-git-ui-client)
* Step 2 : [Download and install Eclipse with and Bnd Tools](#step-2--download-and-install-eclipse-with-bnd-tools)
* Step 3 : [SSH exchange instructions for GitHub](#step-3--ssh-exchange-instructions-for-github)
* Step 4 : [Set up command line environment](#step-4--set-up-command-line-environment)
* Step 5 : [Optional - Setup eGit SSH inside of Eclipse](#step-5--setup-egit-ssh-inside-of-eclipse)
* Step 6 : [Optional - Install ZenHub](#step-5--install-zenhub)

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

#### Step 2 : Download and install Eclipse with Bnd Tools 
To start developing Open Liberty contributors must download the Eclipse IDE for Java Developers and the Bnd Tools plugin for eclipse.  It is recommended to download Eclipse 4.6 (Neon) **or higher** which also includes the eGIT plugin.  Detailed installation instructions along with Java JRE/JDK requirements can be found at this link [Eclipse/Installation](http://wiki.eclipse.org/Eclipse/Installation):

1. [Download the Eclipse Neon](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon3) Download the correct package for your OS and unzip it **twice** in two separate directories. One is for open-liberty, the other for WS-CD-Open.
2. [Install Bnd Tools for your eclipse workspace](http://bndtools.org/installation.html) Install Bnd Tools **ONLY** into the eclipse you wish to use for open-liberty.
2. [Install the required JVM](http://wiki.eclipse.org/Eclipse/Installation#Install_a_JVM). The IBM JDK (version 8 is required by Neon) can be downloaded from [IBM Java Information Manager](http://w3.hursley.ibm.com/java/jim/ibmsdks/java80/index.html). _Mac users: Using Oracle (version >= 1.8.0-131) JDK works just fine._
3. Configure [Eclipse to use the JVM](http://wiki.eclipse.org/Eclipse.ini).
4. **Windows users performance tip:**  Same as above, always start the eclipse client with "Run as Administrator"

**Eclipse workspace directory:** Eclipse will prompt you to select a workspace directory at some point (typically before starting for the first time). Your Eclipse workspace can theoretically be created just about anywhere, however it is recommended that the workspace directory is **not** within the `libertyGit/WS-CD-Open` or `libertyGit/open-liberty directories (the directories created when cloning the repositories). This should avoid headaches with Git attempting to track files and folders related to your Eclipse instance.

So something like:

 `libertyGit/workspaces/open`

 `libertyGit/workspaces/closed`                  

#### Step 3 : Sign up for Enterprise GitHub and Install ZenHub
Sign up for [Enterprise GitHub](https://github.ibm.com/). This utilizes your IBM intranet user id and password via w3id/SSO.

Install ZenHub from our [internal mirror](https://zenhub.innovate.ibm.com/setup/download).

ZenHub allows for viewing GitHub Issues on a task (aka kanban) board, and creation of Epic Issues. For more about ZenHub, see our [Whitewater ZenHub page](https://github.ibm.com/Whitewater/zenhub).

#### Step 4 : Add user to was-liberty
Complete the following steps to add your user-id to the Enterprise Git Hub was-liberty Organization:

1. Navigate to the [issues page](https://github.ibm.com/was-liberty/WS-CD-Open/issues) and create a **New issue** titled: "Add \<your github user id goes here\> to was-liberty".  
2. In the description of the issue, indicate **the squad/team you want to be associated with** (we have created most squads in GH, and will add you). 
3. In the description of the issue, add an **@was-liberty/admin** tag which will alert the administrators to process your request to join was-liberty. 
4. **Save** the issue.

**NOTE:** If you don't know the squad/team where you belong, that's OK. Complete **Steps 4.1 to 4.4** anyway.  Once added to was-liberty, open a 2nd issue asking to be added to a particular team.  The  [Squad/Team list](https://github.ibm.com/orgs/was-liberty/teams) shows our current groups, however this list isn't visible until you're a member of was-liberty.

#### Step 5 : Get a github.com id. 

To work with the **open-liberty** repository once it is moved to open source, you must register for a github.com username.  This username will be used with the DCO process to differentiate between internal and external contributors.
* Navigate to [github.com](https://github.com/join?source=header-home) to register for a new user id / password
* **Step 1:** Enter a username, email address, and password then click the "Create an Account" button.
* **Step 2:** Choose the unlimited public repositories for free and click the "Continue" button.
* **Step 3:** Answer the questions if you want and hit the "Submit" button, else click the "skip this step" link.
* **Step 4:** You will receive an email asking to verify the creation of your account.  Click the link in the email to verify.
* **Step 5:** Add a mapping of your public github id to your private GHE account by going to the [GitHub User Mapper](https://github-user.w3ibm.mybluemix.net/) tool.
  * Click the Authenticate button on the **IBM GitHub Enterprise** side of the screen if available.
  * Click the Authenticate button on the **Public GitHub** side of the screen.
    * Log into Public GitHub when redirected (if your already logged in, skip this step).
    * Click the Authorize strongloop button.
  * Verify that your id shows up in the mapping file by navigating to the [user.csv](https://github-user.w3ibm.mybluemix.net/users.csv) file and searching for either of your ids.

#### Step 6 : SSH exchange instructions for GitHub
For an existing key do the following:
* Check for [Existing SSH keys](https://help.github.com/articles/checking-for-existing-ssh-keys/).
* Add your existing SSH key to your GitHub account via [these instructions](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

For a new SSH key do the following:
* Complete the steps under [Generate a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key) to generate your key.
* Complete the steps under [Adding your SSH key to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent) to add your key.

**NOTE**: All **git** commands which touch the network (fetch, push, pull) use SSH authentication. Ensure that you've started your SSH agent:

```eval "$(ssh-agent -s)"```

#### Step 7 : Set Up Command Line Environment
---
*FIXME this step should not be here as it pre-reqs a later step - how do we user a file we've not yet got?*
---
Note: This step is for people who intend to use command-line git. *THIS IS PROBABLY EVERYONE AS THAT'S WHAT ALL OUR INSTRUCTIONS SAY TO USE eg [[Delivery-Process|Delivery-Process#the-delivery-process]]*

Command line environments can be customized by adding variables, aliases, or functions to your `~/.bashrc` file. For Liberty development, we have a common command line environment checked-in under `tools/git_common.sh`.

Follow [the instructions at the top of the file](https://github.ibm.com/was-liberty/WS-CD-Open/blob/master/tools/git_common.sh) to import `git_common.sh` into your command line environment.

#### Step 8 : Setup eGit SSH inside of Eclipse
 
* Inside of Eclipse navigate to Window -> Preferences -> General -> Network Connections -> SSH2.
* On the General tab, ensure that the "SSH2 home" setting is pointing to the location where your key is stored.
* On the Key Management tab, click the "Load Existing Key" button and select the id_rsa file (or other file if you've named your key differently than the default).
* Enter your passphrase when prompted.
* Optionally, you can enter your passphrase on the Key Management tab to reduce prompts for entering it manually.
* Click OK to complete the configuration.

* Overview [Liberty Start](Liberty-Start)
* Next step: [Step B: Setting up the **open-liberty** repository and workspace](Liberty-Start-Step-B)