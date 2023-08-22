**Gemfile**.  
gem 'puma-daemon', require: false.  
gem 'therubyracer', platforms: :ruby.   

**Gemfile.lock**
Created after bundle install.   

**config/puma.rb**.   
require 'puma/daemon'.      
