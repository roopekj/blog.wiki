`pacman -S ruby ruby-erb`    # ERB is a templating system for embedding Ruby within text documents, but somehow it isn't included in the base install  
`gem install bundle`  
`export PATH=$PATH:~/.local/share/gem/ruby/[VERSION]/bin`  
`bundle config --local path .bundle`    # Othewise, bundle tries to install under /usr/lib and runs into permission issues  
`bundle install`  
`bundle exec jekyll serve`  