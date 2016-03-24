### Directory Setup

After running through the environment setup, create `~/projects`. `mkdir ~/projects`

A `~/Sites/` folder should already be in place.

Individual projects should be installed according to their wiki docs. 

### Github Setup

Enter your name and email, and add an rss key:
 - `git config --global user.name "GITHUB-USERNAME"`
 - `git config --global user.email "GITHUB-EMAIL"`
 - `ssh-keygen -t rsa -b 4096 -C "GITHUB-EMAIL"` (follow instructions - defaults are fine)
 - `cat ~/.ssh/id_rsa.pub` Copy this
 - Go to Github and [add your ssh key](https://github.com/settings/ssh)
When you clone your first project, you will be prompted for the password you used when you generated your ssh key. Save it in your keychain! 

While you are at it, turn on 2-factor auth for GitHub. 