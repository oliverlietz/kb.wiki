installation and usage on Mac OS X (using Ruby 2.2 from [MacPorts](http://www.macports.org))

VirtualBox
==========

[download](https://www.virtualbox.org/wiki/Downloads) and install [VirtualBox](https://www.virtualbox.org) (`VirtualBox-4.3.20-96996-OSX.dmg`)

Veewee
======

install [Veewee](https://github.com/jedi4ever/veewee) (0.4.5.1) with [gem](http://rubygems.org)

`sudo /opt/local/bin/gem2.2 install veewee`<br>

create a box based on [Ubuntu Server](http://www.ubuntu.com/server) 13.10 (`amd64`) with [Docker](https://www.docker.io)

`/opt/local/bin/veewee vbox define 'ubuntu-docker' 'ubuntu-13.10-server-amd64'`<br>
[edit ['ubuntu-docker' definition](/oliverlietz/kb/tree/master/veewee/definitions/ubuntu-docker)]<br>
`/opt/local/bin/veewee vbox build 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox validate 'ubuntu-docker'`<br>
`/opt/local/bin/veewee vbox export 'ubuntu-docker'`<br>

Vagrant
=======

[download](http://www.vagrantup.com/downloads.html) and install [Vagrant](http://vagrantup.com) (`vagrant_1.7.2.dmg`)

`vagrant box add 'ubuntu-docker' 'ubuntu-docker.box'`<br>
`vagrant init 'ubuntu-docker'`<br>
`vagrant up`<br>
`vagrant ssh`<br>
[do something in running VM]<br>
`vagrant destroy` (`suspend`|`halt`|`destroy`)<br>
