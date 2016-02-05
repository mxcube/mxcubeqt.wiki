# Small manual on how to build and view gh-pages before pushing to the git.

In order to easily edit the web page using Markdown format and in order to view the results locally, people are using Jekyll. This is a Ruby tool. Here is how to install it on Linux:

- if your Ruby version is < 2.0.0, upgrade Ruby ; you can follow those
instructions:

1) install rvm (a tool to manage Ruby versions)

```
gpg --keyserver hkp://pgp.mit.edu --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```
(if command above doesn't work -timeout-, use alternative server pgp.mit.edu)

```
\curl -sSL https://get.rvm.io | bash -s stable --ruby
source $HOME/.rvm/scripts/rvm
```
2) install Ruby 2.0.0 (or more recent, if you prefer)

```
rvm install 2.0.0
rvm use 2.0.0
```
3) install bundler and Jekyll itself

```
gem install bundler
gem install jekyll
```
4) clone the web site

```
git clone git://github.com/mxcube/mxcube -b gh-pages ./mxcube-homepage
cd mxcube-homepage
```

5) configure Jekyll

```
printf "source 'https://rubygems.org'\ngem 'github-pages'\n" > Gemfile
bundle install
```
6) You're done! Run a local version of the website like this:

```
bundle exec jekyll serve
```

Then connect your browser to: http://localhost:4000
