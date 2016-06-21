## Development / Reproducibility

The current upribox image is based on [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/) and customized with [ansible](http://www.ansible.com). The Raspbian image can be staged into *production* or *development* mode.

### Prerequisites
* install ansible 1.9.6 (`sudo pip install ansible==1.9.6`)
* make sure to log into your Raspberry via ssh once because ansible uses ~/.ssh/known_hosts for verification (or disable host verification)
* install sshpass (most likely available in your distribution's repositories)
* make sure you have a public/private key pair for ssh on your development machine. ~/.ssh/id_rsa.pub will be automatically added to the authorized_hosts on the Raspberry

### Development Mode
This mode is intended for testing new features and debugging the upribox software. As such log files are persistent and auto software updates are disabled by default.

#### Getting started
* copy environments/development/inventory.sample to environments/development/inventory
* add your RaspberryPi address(es) in the [upriboxes] section in environments/development/inventory
* run the initial setup with `ansible-playbook -i environments/init/inventory setup.yml`
  This command will log into your Raspberry with the default credentials pi/raspberry, create a new user (upri) and delete pi.
  Add `--ask-pass` if you changed the default password.
* from now on, the config can be deployed with `ansible-playbook -i environments/development/inventory site.yml`

#### Production Mode
* copy environments/production/inventory.sample to environments/production/inventory
* add your RaspberryPi address(es) in the [upriboxes] section in environments/production/inventory
* run the initial setup with `ansible-playbook -i environments/init/inventory setup.yml`
  This command will log into your Raspberry with the default credentials pi/raspberry, create a new user (upri) and delete pi.
  Add `--ask-pass` if you changed the default password.
* from now on, the config can be deployed with `ansible-playbook -i environments/production/inventory site.yml`