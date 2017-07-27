### Welcome to the ansible-xnat wiki!

This [Ansible](https://www.ansible.com/get-started) Role provisions a system with necessary dependencies for [XNAT 1.7](https://xnat.org/).

You can use this in combination with [Vagrant](https://www.vagrantup.com/intro/index.html) in order to download a plain Ubuntu 16.04 image and then run the playbook on it. 

That way you will have XNAT set up on a separate environment, including the custom plugins! Time to be happy

Quickstart
----------

Install Ansible

    pip install ansible

If you use [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads.html), just run the following command within the root of this repo:

	vagrant up

If you want to deploy on bare metal

    ansible-playbook site.yml 192.168.0.1,

After the playbook finishes, access under
	
	http://localhost:8080
