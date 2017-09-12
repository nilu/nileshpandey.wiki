# Setup Guide

* Download and Install **iTerm2**
* Download and Install **Xcode**
    * Install **Command Line tools** by typing in `xcode-select --install` in terminal

* Download and Install **Sublime Text 3**
    *  Get `subl` command to work by typing in `sudo ln -s /Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl /usr/bin/subl` into terminal
    * Get a good colour scheme. 
        * `cd ~/Library/Application Support/Sublime Text 3/Packages/User`
        * `git clone git://github.com/MattDMo/Neon-color-scheme.git "Neon Color Scheme"`
        * Preferences -> Color Scheme -> User -> Neon Color Scheme

* Show hidden files by typing in `defaults write com.apple.finder AppleShowAllFiles TRUE` into terminal
    * it will only work when you restart finder. Here is a shortcut: `killall Finder`

* Download and Install **Homebrew** `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* Download and Install **Git**: `brew install git`
    * git config --global user.name "Your Full Name"
    * git config --global user.email "Your Email Address"
    * follow this to generate ssh keys https://help.github.com/articles/generating-ssh-keys/

* Get **MySQL** working (use Google for PostgreSQL)
    * `brew install mysql`
    * `ln -sfv /usr/local/opt/mysql/*plist ~/Library/LaunchAgents` to get it to start on launch
    * `launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist` to get it to start now
* Download and Install **Sequel Pro**

* Install **RVM** with latest **Ruby** and latest **Rails**
    * To speed up process don't download all the documentation: `echo "gem: --no-document" >> ~/.gemrc`
    * `curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --rails`
    * restart terminal
    * Run this: `echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile` so that you can run all rvm commands
    * `source ~/.bash_profile`

* Download and Install **Heroku Toolbelt** from here: https://toolbelt.heroku.com/
* This is how you clone apps: `heroku git:clone -a myapp`
* This is how you set git remotes of private repos: `git remote set-url origin git@github.com:username/reponame.git`

* To configure MySQL database on new heroku app https://devcenter.heroku.com/articles/cleardb
* To configure DNS with Heroku see http://stackoverflow.com/questions/14125175/setup-heroku-and-godaddy
* New syntax of adding Heroku Remote: `heroku git:remote -a project`

* For Rspec, to get old Syntax back: http://makandracards.com/makandra/25409-how-to-remove-rspec-old-syntax-deprecation-warnings

* GitHub autocomplete branches in Terminal: http://code-worrier.com/blog/autocomplete-git/
