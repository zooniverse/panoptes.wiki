It was quite difficult to get Panoptes working under El Capitan

1. Clone the repository `$ git clone git@github.com:zooniverse/Panoptes.git`
1. Set up `rbenv` for ruby versioning
  1. Install rbenv `$ brew install rbenv`
  1. Add rbenv to your `.bash_profile` by inserting the line `eval "$(rbenv init -)"`
  1. Use rbenv to install Ruby 2.3 `$ rbenv install 2.3.0`
  1. Update rbenv versions info `$ rbenv rehash`
  1. Restart your terminal
1. Tell rbenv to use rails 2.3 for panoptes by running `$ echo "ruby-2.3.0" > .ruby-version`
1. Try `$ bundle install`. It will fail while trying to compile libv8
1. Get a working version of libv8 by doing the following:
  1. Remove existing v8 from your system `$ brew uninstall v8`
  1. Remove existing libv8 gem `$ gem uninstall libv8`
  1. `$ brew tap homebrew/version`
  1. `$ brew install v8-315`
  1. `$ brew link --force v8-315`
  1. `$ gem install libv8 -- --with-system-v8`
  1. (steps from https://github.com/cowboyd/therubyracer/issues/359#issuecomment-121931643 )
1. `$ gem install therubyracer`
1. `$ bundle install`
1. Install `docker`
  1. `$ brew cask install virtualbox`
  1. Follow setup directions for docker here: https://docs.docker.com/engine/installation/mac/
1. Start docker image
  1. Launch `docker Quickstart Terminal`
  1. `$ docker-machine start default`
  1. `$ docker-machine env`
  1. `$ docker-compose build`
  1. `$ docker-compose up`
1. `$ rake db:migrate`
  1. Currently this is failing to connect :/