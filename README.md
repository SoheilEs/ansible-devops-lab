# Ansible DevOps Lab

This project is a simple DevOps practice lab using Ansible.

## What it does

- Installs Docker on a server
- Runs a simple web application (Nginx container)
- Installs and starts Nginx
- Uses Ansible roles to organize tasks

## Structure

- common → basic server setup
- docker → install Docker
- app → run web app container
- nginx → install Nginx

## How to use

1. Add your server in inventory file:

inventories/dev/hosts.ini

Example:
[web]
server1 ansible_host=192.168.1.10 ansible_user=ubuntu

2. Run playbook:

ansible-playbook -i inventories/dev/hosts.ini playbooks/site.yml

## Requirements

- Ansible installed
- SSH access to server
- Ubuntu or Debian server

## Goal

Learn Ansible and basic DevOps automation:
- server setup
- container deployment
- automation with roles
