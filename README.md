# Project 20 — Jenkins + Ansible for Server Configuration

This project demonstrates using **Jenkins** to trigger **Ansible** playbooks for server automation.

## Features
- Jenkins pipeline triggers Ansible.
- Playbook installs Apache on remote Ubuntu server.
- Deploys a custom index.html page.

## Steps
1. Set up Jenkins (with Ansible installed).
2. Add SSH key in Jenkins credentials (ID: `ansible-ssh-key`).
3. Update `inventory.ini` with your server IP.
4. Run pipeline → Apache auto-configured on server.

## Repo
[GitHub Repo](https://github.com/Raghavachari93/jenkins-ansible.git)

