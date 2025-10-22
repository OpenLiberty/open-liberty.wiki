How do I know if I'm already setup?

2 ways...

1) Look for a commit done by you pushed from your local machine in GH UI

2) Run the `git config --list` command and look for these properties - especially

   `user.name=Chuck Bridgham`

   `user.email=cbridgha@us.ibm.com` # If possible use your IBM email

   `user.signingkey=/Users/chuckbridgham/.ssh/id_ed25519.pub`

   `gpg.format=ssh`

   `commit.gpgsign=true` # Will always sign all commits automatically

I am setup for ssh key signing - this is the simplest setup for commit signing.  You can also use GPG keys, but setup is more involved: 

Run these commands:
git config --global gpg.format ssh
    git config --global user.signingkey ~/.ssh/id_ed25519 # you can use your existing key used for ssh authentication.
    git config --global commit.gpgsign true # Optional: Sign all commits by default

