Welcome to the photomanager wiki!

This wiki is a work in progress (well, the entire project is). Definitely not ready for production usage.

## Development Environment Setup

* You want to have [Vagrant](https://www.vagrantup.com/) installed.
* You also need [Virtualbox](https://www.virtualbox.org/).

Clone this repository, then run

```bash
vagrant up
```

in the root directory. Vagrant will take care of the rest of the provisioning.

Then, to get a shell inside your virtual machine that Vagrant just provisioned, run

```bash
vagrant ssh
```

Inside this shell, you will need to

```bash
sudo su
```

to get a `root` prompt (some of what `photomanager` does requires `root` - `os.chroot` for instance).

Then,

```bash
cd /home/vagrant/photomanager
pipenv install --dev --deploy
```

to install all dependencies. Finally, to start the development servers, run

```bash
/home/vagrant/photomanager/scripts/start_servers.sh
```