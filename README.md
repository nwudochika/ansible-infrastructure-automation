# Ansible Infrastructure Automation
This repository demonstrates practical Ansible automation skills, progressing from ad-hoc commands and multi-play playbooks to a fully structured, reusable Ansible role. The project focuses on applying real-world configuration management practices using Ansible.

![Ansible Infrastructure Automation IMAGE](./images/Ansible%20Infrastructure%20Automation.png)

# Project Overview
- Set up 1 Ansible Controller (Ubuntu)

- Set up 4 clients:
 - 2 x Ubuntu
 - 2 x Amazon Linux 2023

- Infrastructure & Configuration
 - All nodes communicate over SSH using key-based authentication
 - Inventory is grouped to target Ubuntu and Amazon Linux hosts independently

- Verify connectivity using the Ansible ad-hoc ping module

ansible all -m ping

Expected result:
SUCCESS => ping: pong

![Adhoc ping IMAGE](./images/Ansible%20ad-hoc%20ping%20image.png)

- Write a playbook with THREE plays:
 1. Deploy Apache Web Server with a custom message on Ubuntu clients
 2. Install Git on all Ubuntu clients
 3. Use the DEBUG module to display the name of all hosts using a variable.

- Refactor the playbook into a "reusable Ansible role".

## Repo Structure
![repo structure](./images/Repo%20structure.png)

- Execute the ansible role playbook:
ansible-playbook apache-role-playbook.yml

![Ansible execute IMAGE](./images/ansible%20execute1.png)
![Ansible execute IMAGE](./images/ansible%20execute2.jpg)

## Custom message from index.html accessible via browser when IP of Ubuntu clients is pasted in browser
![display message IMAGE](./images/Display%20message.png)