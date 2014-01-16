This page attempts to explain how to set up and get Nasjonal Turbase running on your local machine for development and testing purposes.   

### Requirements

* [Vagrant](http://www.vagrantup.com/)
* [VirtualBox](https://www.virtualbox.org/)

### Vagrant

Upon boot Vagrant does the following;

1. Installs Node.JS, MongoDB, and Redis
2. Installs NPM package dependencies
3. Installs dotCloud CLI

### Start

```shell
git clone git@github.com:Turistforeningen/nasjonalturbase.git && cd /nasjonalturbase
vagrant up && vagrant ssh
```

### Stop

```shell
vagrant destroy
```

## MongoDB

### Config

`/etc/mongodb.conf`

### Data path

`/var/lib/mongodb`