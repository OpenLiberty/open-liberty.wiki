Very soon we'll be enforcing signed commits (For both GitHub and GitHub Enterprise) - many have set this up already.

## How do I know if I'm already setup?

1) Look for a commit done by you pushed from your local machine in GH UI - It will show "Verified". If you see this then you are done thanks for your time!


<img alt="A verified signed commit in github" src="https://github.com/user-attachments/assets/c58202f7-d03f-4ced-9c3a-004056315cef" />

2) Not sure?  Run the `git config --list` command and look for these properties - especially with these keys

   - `user.name=Chuck Bridgham`  # Full Name
   - `user.email=cbridgha@us.ibm.com`  # Use your IBM email  
   - `user.signingkey=/Users/chuckbridgham/.ssh/id_ed25519.pub`  # Key being used
   - `gpg.format=ssh`  # The format of the key - if already using gpg style key, skip adding this
   - `commit.gpgsign=true`  # Will always sign all commits automatically  

## OK I'm not setup What now?

### ssh key signing 
Using an SSH key is the simplest setup for commit signing.  You can also use [GPG keys](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key), but setup is much more involved.

Users who aren't setup won't have the Signing Keys section in the account settings. They'll need to add it by clicking New SSH Key and choosing Signing Key from Key type dropdown on the Add SSH Key panel.
There should be a key listed under "Signing key". **If this key in place was created using a non-ibm email - you should create a new key and upload again.**

<img alt="Existing SSH Keys" src="https://github.com/user-attachments/assets/c6544d49-69e0-4d7e-b347-9abab647fc99" />


If you need to create a new SSH key, run this command, specifying your IBM email:

    `ssh-keygen -t ed25519 -C "your_email@ibm.com"`  

Then add the key under "Signing key" in account settings (Above picture)

### Run these commands:

- Set the format to SSH

    `git config --global gpg.format ssh`

- Identify which key to use (You can use your existing key used for ssh authentication)

    `git config --global user.signingkey ~/.ssh/id_ed25519.pub`

- Sign all commits by default

    `git config --global commit.gpgsign true`

**Optional**: What if I want to sign previous commits?
(After doing the setup you can use the "-S" flag that will "gpg-sign" the commit.)
* To amend only the most previous commit:
  `git commit -S --amend`  
* To sign the last two commits: `git rebase -S HEAD~2`  

**Optional**: To verify your signed commits in git log (`git log --show-signature`) you need to create a "allowed_signers" file that lists the email / pub key.  
Example "allowed_signers" contents:  
    `example@gitlab.com namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAmaTS47vRmsKyLyK1jlIFJn/i8wdGQ3J49LYyIYJ2hv`

Then add this property pointing git to this file:  
    `git config --global gpg.ssh.allowedSignersFile "$(pwd)/allowed_signers"`

