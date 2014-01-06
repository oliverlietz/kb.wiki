installation and usage on Mac OS X (using Ruby 2.0 from [MacPorts](http://www.macports.org))

VirtualBox
==========

[download](https://www.virtualbox.org/wiki/Downloads) and install [VirtualBox](https://www.virtualbox.org) (`VirtualBox-4.3.6-91406-OSX`)

Veewee
======

install [Veewee](https://github.com/jedi4ever/veewee) (0.3.12) with [gem](http://rubygems.org)

`sudo /opt/local/bin/gem2.0 install veewee`<br>

create a box based on [Ubuntu Server](http://www.ubuntu.com/server) 13.10 (`amd64`) with [Docker](https://www.docker.io)

`/opt/local/bin/veewee vbox define 'ubuntu-docker' 'ubuntu-13.10-server-amd64'`<br>
[edit ['ubuntu-docker' definition](/oliverlietz/kb/tree/master/veewee/definitions/ubuntu-docker)]<br>
`/opt/local/bin/veewee vbox build 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox validate 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox export 'ubuntu-docker'`<br>

Vagrant
=======

[download](http://downloads.vagrantup.com) and install [Vagrant](http://vagrantup.com) (`Vagrant-1.4.2.dmg`)

`vagrant box add 'ubuntu-docker' 'ubuntu-docker.box'`<br>
`vagrant init 'ubuntu-docker'`<br>
`vagrant up`<br>
`vagrant ssh`<br>
[do something in running VM]<br>
`vagrant destroy` (`suspend`|`halt`|`destroy`)<br>
