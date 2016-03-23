### Setting up a new system

Install the following: 
 - [Chrome](https://www.google.com/chrome/)
 - [Slack](https://itunes.apple.com/us/app/slack/id803453959?mt=12)
 - [iTerm2](https://www.iterm2.com/)
 - [Sequel Pro](http://www.sequelpro.com/)
 - [1Password](https://thinkshout.1password.com/teamjoin/email)
 - [Adobe Creative Cloud](https://www.adobe.com/creativecloud.html) (optional)
 - [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12) this needs Command line tools, here's how to [verify they were installed](http://stackoverflow.com/questions/29483364/how-do-you-install-xcode-and-the-command-line-tools-on-yosemite). 

### Run the Install Script
Download the [script](https://github.com/thinkshout/ts_recipes/blob/master/environment_setup.sh) to your user folder and run it: `./environment_setup.sh`. It will install the following:
 - Git
 - wget
 - MySQL
 - Apache (replacing the system Apache)
 - Versions
 - Services
 - Dnsmasq
 - Drush
 - Composer
 - Xdebug
 - Drupal Code Sniffer
 - Ruby 2.2 using Rbenv
 - Bundler

Addition things to install that will allow you to do frontend work:
 - NPM: `brew install npm;npm install -g npm@latest;`
 - Grunt may be needed on a per-project basis: `npm install -g grunt-cli` or `npm install grunt@0.4.0` (for example)
 - RVM: `curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --rails` 
 - Compass: `brew install compass;rvm @global do gem install compass`

Other really helpful things:
 - 
