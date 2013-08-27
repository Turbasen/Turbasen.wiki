This page attempts to explain how to get started with the core code base of NTB. `NB` This is not a getting guide for how to use NTB, for that please see this page.   

### Requirements

* [Vagrant](http://www.vagrantup.com/)
* [VirtualBox](https://www.virtualbox.org/)

### MongoDB Configuration

Add your MongoDB credentials to the `config/mongodb-auth.txt` file or just copy the default credentials `mongodb://localhost:27017/ntb_test`. These credentials will be used when `MODE` is either `development` or `stage`.

```bash
cp config/mongodb-auth-default.txt config/mongodb-auth.txt
```

### Vagrant Bootstrap

The Vagrant virtual machine installs all dependencies upon bootstrap and replicates the production environment for NTB. Bootstrap script for Vagrant virtual machine can be found [here](https://github.com/Turistforeningen/nasjonalturbase/blob/master/Vagrantfile).  

1. Installs MongoDB, and NodeJS + NPM via NVM
2. Copy production database; initiate replica set
3. Installs NPM package dependencies 

### Getting started

```shell
git clone git@github.com:Turistforeningen/nasjonalturbase.git ntb
cd ntb
vagrant up
vagrant ssh
```

### Terminating

```shell
vagrant destroy
```