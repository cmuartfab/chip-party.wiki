# Intro
[Ansible](https://www.ansible.com/quick-start-video) seems to be the right way to do this.

Some additional references:
- [Good RPi Ansible Example] (https://github.com/Condla/ansible-playground/tree/master/raspbian-bootstrap)
- [Good Ansible tutorial] (https://serversforhackers.com/an-ansible-tutorial)

# Before starting
We het up password-less ssh like [this](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md) or [this](http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/).  The process involves:

1. Generate ssh keys if you don't have them.  If you see two files called "id_rsa" when you run:
`ls -l ~/.ssh`

2. Copy your public key to the Chip; easiest way is to install ssh-copy-id with brew and run it:   
```
brew install ssh-copy-id
ssh-copy-id
```
3. Copy your public ssh key (from the controller computer) to all hosts, one by one:  
`ssh-copy-id root@192.168.1.104`

4. Install Ansible
`brew install ansible`

# Set up the hosts (i.e. the CHIPS):
Edit the file called "hosts" to add the following:
```
[chipchestra]
chip1 ansible_ssh_host=192.168.1.101 ansible_ssh_user=root ansible_ssh_pass=chip host_key_checking=false
chip4 ansible_ssh_host=192.168.1.104 ansible_ssh_user=root ansible_ssh_pass=chip host_key_checking=false
```
This creates a "group" called `chipchestra` with two hosts called `chip1` and `chip4`; IP address and login credentials follow

# Using Ansible Ad-Hoc Commands:

Ping all servers in "Chipchestra" group:  
`ansible chipchestra -m ping`

Execute shell command on all hosts:  
`ansible chipchestra -s -m shell -a 'ls -l'`

Use RSync to synchronize a folder on the controller computer with one on remote hosts:
```
ansible chipchestra -m synchronize -a "src=/Users/ali/Documents/Development/chip-party/chip-ansible/files/pd-patches dest=/samba-share/"
```

# Using Ansible Playbooks
Run a playbook from the controller computer:  
`ansible-playbook playbook.yml`