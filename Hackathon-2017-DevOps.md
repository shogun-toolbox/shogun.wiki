# shogun-toolbox/infra repository

Small summary of the repo:

- buildbot: http://buildbot.shogun-toolbox.org:8080 the jobs are configured in the Python scripts.
- packer: is used to reproduce environments (e.g. debian jessie, centos) in aws.

# Coverity

Static code analysis.
Dashboard: https://scan.coverity.com/projects/shogun-toolbox-shogun?
View defects.

# Cloud

- The cost is too high, we may need to shut it down (~1k USD in October).
- Configuration with DC OS: https://dcos.io/ 

# Shogun in gitter

We still have logs in there! This comes from the proxy shogungitter in the irc channel.
https://gitter.im/shogun-toolbox/shogun
https://gitter.im/shogun-toolbox/shogun/archives

# Packages

Ubuntu ppa with buildbot-generated packages. 
apt.shogun.ml in hedonism for Debian packages.

Windows builds with appveyor connected to GitHub's PRs as well as Travis.

Conda packages: shogun, shogun-cpp. Linux, osx, and Windows.
https://anaconda.org/conda-forge/shogun

# Action items

- Buildbot jobs must be green! This needs to be a joint effort. http://buildbot.shogun-toolbox.org:8080/#/waterfall
- Periodic devops sessions to transfer Viktor's knowledge.