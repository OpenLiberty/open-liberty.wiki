Very soon we'll be enforcing signed commits - many have set this up already.

How do I know if I'm already setup?

2 ways...

1) Look for a commit done by you pushed from your local machine in GH UI - It will show "Verified"


<img width="1881" height="111" alt="Screenshot 2025-10-22 at 7 19 42 AM" src="https://github.com/user-attachments/assets/c58202f7-d03f-4ced-9c3a-004056315cef" />

2) Run the `git config --list` command and look for these properties - especially

   `user.name=Chuck Bridgham`  
   `user.email=cbridgha@us.ibm.com` # If possible use your IBM email  
   `user.signingkey=/Users/chuckbridgham/.ssh/id_ed25519.pub`  
   `gpg.format=ssh`  
   `commit.gpgsign=true` # Will always sign all commits automatically  

I am setup for ssh key signing - this is the simplest setup for commit signing.  You can also use GPG keys, but setup is much more involved: https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key

Choose the ssh key:
Assuming you already have an ssh key setup for Github authentication - use that...  
If not run this command:
    `ssh-keygen -t ed25519 -C "your_email@example.com"`  

Run these commands:  
    `git config --global gpg.format ssh`  
    `git config --global user.signingkey ~/.ssh/id_ed25519.pub # You can use your existing key used for ssh authentication.`  
    `git config --global commit.gpgsign true # Sign all commits by default.`  

What if I want to sign previous commits?
(After doing the setup you can use the "-S" flag that will "gpg-sign" the commit.)
* `git commit -S --amend # to amend previous commit`  
* `git rebase -S HEAD~2 # sign last two commits`  

Optional: To verify your signed commits in git log (`git log --show-signature`)
