installation and usage on Mac OS X (using Ruby 1.9 from [MacPorts](http://www.macports.org))

VirtualBox
==========

[download](https://www.virtualbox.org/wiki/Downloads) and install [VirtualBox](https://www.virtualbox.org) (`VirtualBox-4.3.2-90405-OSX.dmg`)

Veewee
======

install [Veewee](https://github.com/jedi4ever/veewee) (0.3.12) with [gem](http://rubygems.org)

`sudo /opt/local/bin/gem1.9 install fog -v 1.8` ([#611](https://github.com/jedi4ever/veewee/issues/611))<br>
`sudo /opt/local/bin/gem1.9 install veewee`<br>

create a box based on [Ubuntu Server](http://www.ubuntu.com/server) 13.10 (`amd64`) with [Docker](https://www.docker.io)

`/opt/local/bin/veewee vbox define 'ubuntu-docker' 'ubuntu-13.10-server-amd64'`<br>
[edit ['ubuntu-docker' definition](/oliverlietz/kb/tree/master/veewee/definitions/ubuntu-docker)]<br>
`/opt/local/bin/veewee vbox build 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox validate 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox export 'ubuntu-docker'`<br>

Vagrant
=======

[download](http://downloads.vagrantup.com) and install [Vagrant](http://vagrantup.com) (`Vagrant-1.3.5.dmg`)

`/Applications/Vagrant/bin/vagrant box add 'ubuntu-docker' 'ubuntu-docker.box'`<br>
`/Applications/Vagrant/bin/vagrant init 'ubuntu-docker'`<br>
`/Applications/Vagrant/bin/vagrant up`<br>
`/Applications/Vagrant/bin/vagrant ssh`<br>
[do something in running VM]<br>
`/Applications/Vagrant/bin/vagrant destroy` (`suspend`|`halt`|`destroy`)<br>
