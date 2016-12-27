# Intro
[Ansible](https://www.ansible.com/quick-start-video) seems to be the right way to do this.

Good RPi Ansible Example: https://github.com/Condla/ansible-playground/tree/master/raspbian-bootstrap
Good Ansible tutorial: https://serversforhackers.com/an-ansible-tutorial

# Install Ansible:
`brew install ansible`

# Usefule Ansible Commands:

Ping all servers in "Chipchestra" group:  
`ansible chipchestra -m ping`

Execute playbook for all hosts:  
`ansible-playbook playbook.yml`

Execute shell command on all hosts:  
`ansible all -s -m shell -a 'ls -l'`