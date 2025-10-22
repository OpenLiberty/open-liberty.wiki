Very soon we'll be enforcing signed commits - many have set this up already.

### How do I know if I'm already setup?

1) Look for a commit done by you pushed from your local machine in GH UI - It will show "Verified"


<img width="2000" height="111" alt="Screenshot 2025-10-22 at 7 19 42 AM" src="https://github.com/user-attachments/assets/c58202f7-d03f-4ced-9c3a-004056315cef" />

2) Run the `git config --list` command and look for these properties - especially

   `user.name=Chuck Bridgham`  
   `user.email=cbridgha@us.ibm.com` # If possible use your IBM email  
   `user.signingkey=/Users/chuckbridgham/.ssh/id_ed25519.pub`  
   `gpg.format=ssh`  
   `commit.gpgsign=true` # Will always sign all commits automatically  

### ssh key signing 
This is the simplest setup for commit signing.  You can also use GPG keys, but setup is much more involved: https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key

Choose the ssh key:
Assuming you already have an ssh key setup for Github authentication (Here is the key used in GH UI account settings)

<img width="1975" height="828" alt="Screenshot 2025-10-22 at 9 24 30 AM" src="https://github.com/user-attachments/assets/c6544d49-69e0-4d7e-b347-9abab647fc99" />


If not run this command:
    `ssh-keygen -t ed25519 -C "your_email@example.com"`  
    Then add the key under "signing key" in account settings (Above)

### Run these commands:  
    `git config --global gpg.format ssh`  
    `git config --global user.signingkey ~/.ssh/id_ed25519.pub # You can use your existing key used for ssh authentication.`  
    `git config --global commit.gpgsign true # Sign all commits by default.`  

What if I want to sign previous commits?
(After doing the setup you can use the "-S" flag that will "gpg-sign" the commit.)
* `git commit -S --amend # to amend previous commit`  
* `git rebase -S HEAD~2 # sign last two commits`  

**Optional**: To verify your signed commits in git log (`git log --show-signature`) you need to create a "allowed_signers" file that lists the email / pub key.  
Example "allowed_signers" contents:  
    `example@gitlab.com namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAmaTS47vRmsKyLyK1jlIFJn/i8wdGQ3J49LYyIYJ2hv`

Then add this property pointing git to this file:  
    `git config --global gpg.ssh.allowedSignersFile "$(pwd)/allowed_signers"`

