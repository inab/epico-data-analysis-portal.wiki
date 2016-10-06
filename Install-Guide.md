# BLUEPRINT / EPICO data analysis portal Installation Guide
## Prerequisites

The generation of the BLUEPRINT / EPICO data analysis portal depends on [NodeJS](https://nodejs.org/en/) 0.12.x or later, [Ruby](https://www.ruby-lang.org/en/) and [RubyGems](https://rubygems.org/). If you are installing on Ubuntu 14.04, you have to run next commands using `sudo` or as root, in order to install these dependencies:

```bash
apt-get install build-essential g++ wget ruby2.0-dev
# Next sentence allows you to choose the active version of ruby
update-alternatives --config ruby

# Next sentences download, compile and install NodeJS
wget https://nodejs.org/download/release/latest-v4.x/node-v4.6.0.tar.xz
tar xf node-v4.6.0.tar.xz
cd node-v4.6.0
./configure
make
make install
cd /tmp
rm -rf /tmp/node-v*
```
and next commands must be run as the user which is preparing the data analysis portal:

```bash
cd "${HOME}"
gem install --user-install compass
for gemdir in $(gem env gempath | tr ':' ' ') ; do
    PATH="$gemdir/bin:${PATH}"
done
export PATH
```

## Downloading the data analysis portal code for version 1.0.3.1

```bash
git clone -b v1.0.3.1 https://github.com/inab/epico-data-analysis-portal.git
cd epico-data-analysis-portal
```
## Installation of additional tools

We install all the development tools based on NodeJS (grunt, bower, etc…), which will be installed in ‘node_modules/.bin’ subdirectory:

```bash
npm install
PATH="${PWD}/node_modules/.bin:${PATH}"
```

Next step before preparing the code is the [configuration setup](Setup-Guide)