# Installing Gem dependencies

Akasha  requires gem dependencies to be installed and these are declared in the `Gemfile` and the `Gemfile.lock` in the base
directory of the project. The `Gemfile` declares the required dependencies while the `Gemfile.lock` is
generated when a specific set of dependencies are selected to fulfil the dependencies.

[Bundler](http://gembundler.com/) is the tool used to install and manage gem dependencies. You _may_ need to
install `bundler` if it is not already installed. You can check if if `bundler` is installed by running
`bundle exec gem list | grep bundler` and expect to see it output to the console if it is installed.

    $ bundle exec gem install bundler
    $ rbenv rehash

To install Buildr and the other gem dependencies you then need to do the following.

    $ bundle install
    $ rbenv rehash
