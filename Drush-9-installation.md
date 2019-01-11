Drush 9 handles aliases differently, these steps update them.
Follow the installation steps below.
Sources (not needed for install, just for reference in case things go wrong):
https://github.com/pantheon-systems/terminus-aliases-plugin
https://pantheon.io/blog/drush-940-release-available-pantheon

1. `cd ~`
2. `cgr update pantheon-systems/terminus`
3. `mkdir -p ~/.terminus/plugins`
4. `cd ~/.terminus/plugins`
5. `git clone git@github.com:pantheon-systems/terminus-aliases-plugin.git`
6. `cd terminus-aliases-plugin`
7. `composer install --no-dev`
8. `terminus alpha:aliases`