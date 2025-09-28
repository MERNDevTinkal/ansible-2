
Project Overview

This project is a hands-on learning project for Ansible, focused on automating tasks across multiple hosts using a single control node. It covers the basics of inventory management, modules, ad-hoc commands, and playbooks.

I have set up a control node and 3 managed hosts to practice tasks like pinging hosts, copying files and directories, and using various Ansible modules in both ad-hoc and playbook mode. This project demonstrates the core concepts of automation, configuration management, and idempotency in Ansible.

Project Structure
ansible-2/
├── inventory.ini        # Hosts listed in INI format
├── inventory.yaml       # Hosts listed in YAML format
├── playbook.yaml        # Example playbook for tasks
├── ansible.cfg          # Configuration file for Ansible

Key Concepts Learned
1. Control Node & Managed Nodes

Control Node: The machine from which Ansible commands are executed.

Managed Nodes: The hosts that are controlled by the control node via SSH.

2. Inventory

Two types of inventory files are included:

inventory.ini → INI format

inventory.yaml → YAML format

Lists all managed hosts and groups them for targeted operations.

3. Ad-Hoc Commands

Used to quickly perform tasks without creating a playbook.

Examples include pinging all hosts, copying files, and checking system info.

4. Modules

Learned and practiced various Ansible modules, such as:

ping → Check connectivity

copy → Copy files and directories

file → Manage directories and permissions

5. Playbooks

playbook.yaml demonstrates tasks automation with YAML syntax.

Shows how to execute multiple tasks sequentially on multiple hosts.

Ensures idempotency — tasks run safely without unwanted changes.

Example Commands
Ping all hosts
ansible all -i inventory.ini -m ping

Copy a file to managed hosts
ansible all -i inventory.ini -m copy -a "src=sample.txt dest=/tmp/sample.txt"

Run playbook
ansible-playbook -i inventory.ini playbook.yaml

Learning Outcomes

Gained hands-on experience with control and managed nodes.

Learned the difference between ad-hoc commands and playbooks.

Practiced copying files/directories and pinging hosts.

Understood modules, inventory formats, and idempotent tasks.

Future Enhancements

Add roles to organize playbooks better.

Include handlers for service restart.

Integrate with dynamic inventories for cloud environments like AWS.

 This project demonstrates my understanding of Ansible automation and basic configuration management, suitable for learning and small-scale practical usage.
