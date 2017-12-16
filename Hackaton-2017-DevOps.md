Buildbot - infra private repo.
Valgrind memleak needs fixing. Related to the xml output format from valgrind. There is an xml to html converter (xsltproc) where the error is.
	Release job (at commit to master).
	Top hint: `buildbot checkconfig` after changing stuff.

Packer is used to reproduce environments (e.g. debian jessie, centos) in aws.

Coverity - weekly job. Static code analysis.

Cloud - the cost is too high, we may need to shut it down.
	~1k USD in October
	Configuration with DC OS: https://dcos.io/ 
	This also popped up in the discussion: https://www.terraform.io/ 

Shogun in gitter (gitter.im). We still have logs in there! This comes from the proxy shogungitter in the irc channel.
https://gitter.im/shogun-toolbox/shogun

Launchpad ppa for Ubuntu, buildbot generated packages. Nightly. 
apt.shogun.ml in hedonism for Debian packages. Nightly and stable release.

Windows builds - appveyor. There is also a machine with a Windows VM.

Conda packages: shogun, shogun-cpp. Linux, osx, and Windows.
https://anaconda.org/conda-forge/shogun

TODO java packages. It should be done with Maven.
http://central.sonatype.org

Action items: periodic devops sessions to transfer Viktor's knowledge.
