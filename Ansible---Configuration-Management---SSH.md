# SSH Setup
On linux follow instructions at https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2.
On windows follows instructions at https://www.digitalocean.com/community/tutorials/how-to-use-ssh-keys-with-putty-on-digitalocean-droplets-windows-users.

# Ansible with Username 
Not recommend.  Use ssh keys instead.

Use the --ask-pass option to use username and password instead of ssh key.

```bash
ansible-playbook playbook.yml --ask-pass --user=TheUserName -i /path/to/hosts/file
```

# Parallelism
-f 10 parallelism level of 10 servers at once.  Replace 10 with however many servers to want to run at the same time.



# Ansible SSH problems with Vagrant

For example you get the message.
"""
FATAL: no hosts matched or all hosts have already failed -- aborting
"""
If you have already created the vm and destroyed it and recreated this is probably caused by a host idenfication change. SSH does not like it.

Test this out by running something like
```bash
ssh vagrant@192.168.40.4
```
If you get the __remote host identifcation has changed warning__, remove the host with the following command.

```bash
ssh-keygen -R 192.168.40.4
```
Obviously replacing the IP with the IP of your virtual machine.
