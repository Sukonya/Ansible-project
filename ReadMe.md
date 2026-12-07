Ansible Lab – Setup, Implementation, Learnings and Troubleshooting

## Introduction
The purpose of this project is to learn and practise Ansible automation using multiple Ubuntu Server virtual machines. The lab focuses on understanding how Ansible communicates with managed nodes, manages users, configures system services, and automates repetitive administrative tasks.

The project uses Ansible on one control node to manage three servers including itself. 

## Lab Environment
The lab consists of three Ubuntu Server virtual machines running on VirtualBox.

Server 1 acts as the Ansible control node. Its hostname is server1, its IP address is 10.10.10.3, and its login user is vboxuser.

Server 2 acts as a managed node. Its hostname is server2, its IP address is 10.10.10.7, and Ansible connects to it using ansibleuser1.

Server 3 is another managed node. Its hostname is server3, its IP address is 10.10.10.6, and Ansible connects to it using ansibleuser2.

All three virtual machines are connected through a VirtualBox NAT Network named ansiblenet, using the subnet 10.10.10.0/24. 

The Ansible control node uses Ubuntu Server 26.04.1 LTS. The Ansible project is maintained in /home/vboxuser/ansible.

## Ansible Configuration and Inventory
The ansible.cfg file contains the default configuration for the project.

The inventory is specified as ./inventory/hosts.ini, the roles directory is set to ./roles, and host key checking is enabled. (Host key checking in Ansible is a default security mechanism that verifies the cryptographic SSH identity of a remote managed node against your control node'sHost key checking in Ansible is a default security mechanism that verifies the cryptographic SSH identity of a remote managed node against your control node's known_hosts file before executing tasks.) file before executing tasks)

The inventory contains three machines divided into two groups: control and managed.

The control group contains Server 1, which uses ansible_connection=local. This means Ansible executes tasks directly on the control node rather than connecting to it through SSH.

The managed group contains Server 2 and Server 3. Their IP addresses and SSH usernames are specified in the inventory so Ansible knows where and how to connect.

Both groups are included under a parent group named test.

The parent group is important because the playbooks use hosts: test to target all three machines together.

Ansible inventory groups can be nested using the :children syntax. This allows multiple groups to be treated as one larger group when executing a playbook.

## Understanding Group Variables
The project uses a group_vars directory to define variables for inventory groups.

The file group_vars/test.yml contains variables that apply to the inventory group named test.

Inside this file, a variable named user stores account information for each server. Each server has its own list of usernames and passwords.

It is important to understand the difference between the filename and the variable name. test.yml is the group variable file associated with the inventory group test. The variable named user is the actual data defined inside that file.

Ansible automatically loads group variables when their filenames match the relevant inventory group.

The user-management role uses the built-in Ansible variable inventory_hostname to identify the current machine being configured. For example, when the playbook runs against Server 2, inventory_hostname evaluates to server2.

The expression user[inventory_hostname] selects the account list belonging to that particular server.

This allows one playbook to create different user accounts on different machines without requiring separate playbooks for each server.

One security consideration is that passwords stored in ordinary YAML files are not automatically encrypted. Ansible Vault can be used to encrypt sensitive variable files. The no_log: true setting in the user-creation task also prevents sensitive information from appearing in task output.
## User Management Using Ansible Roles
The first practical automation task was creating Linux user accounts across all three virtual machines.

Instead of manually creating users on each server, Ansible was used to automate the process through its built-in ansible.builtin.user module.

The user-management role reads the account information from group_vars/test.yml and creates the relevant accounts on each machine.

The task uses a loop to process multiple user entries. During each iteration, the current entry is stored in the variable item.

The username is accessed using item.username, while the password is accessed using item.password.

The password is processed using the password_hash('sha512') filter before being passed to the Linux user module. This ensures that the password is supplied as a hash rather than plain text.

The task also uses state: present, which ensures that the account exists, and create_home: true, which creates a home directory for the account if required.

The role is executed through a playbook targeting the test inventory group. The playbook uses become: true because creating Linux users requires elevated privileges.
## Understanding Ansible Roles
An Ansible role is a way of organizing related automation tasks into reusable components.

For example, the user-management tasks are organized under a role named user, while the Chrony configuration tasks are organized under a role named chrony.

Ansible follows a standard role structure and automatically looks for specific files when a role is executed.

For example, when a playbook includes the chrony role, Ansible automatically looks for its main task file at roles/chrony/tasks/main.yml.

Similarly, it looks for the role's handlers at roles/chrony/handlers/main.yml.

During the project, I initially created the Chrony task file as roles/chrony/tasks.yml instead of placing it inside a tasks directory as main.yml. Although custom filenames and locations can be used, Ansible does not automatically recognize tasks.yml as the default task entry point of a role.

A custom file can still be used by explicitly importing it from the standard tasks/main.yml file. However, following the standard structure is simpler and makes the project easier to maintain.

Ansible does not require every file to follow a particular naming convention, but it does have predefined locations that it automatically recognizes.
## Understanding Handlers
Handlers are special tasks that execute only when they are notified by another task that reports a change.

They are particularly useful when a configuration change requires a service to be restarted. For example, when a new NTP pool is added to the Chrony configuration file, Chrony needs to be restarted so that it can apply the updated configuration.

Instead of restarting Chrony every time the playbook runs, the configuration task uses notify: Restart chrony.

The handler named Restart chrony then restarts the service only when the configuration task reports a change.

An important issue encountered during implementation was placing the handlers section directly inside roles/chrony/tasks/main.yml.

This caused an error because a role's main task file expects a list of tasks, not a playbook containing separate tasks and handlers sections.

There are two valid ways to organize handlers:
- In a role, place them in roles/chrony/handlers/main.yml.
- In a standalone playbook, define handlers: under the play, at the same level as tasks:.

Another important detail is that the handler name and the name specified in notify must match exactly.
## Chrony and NTP Configuration
The second major practical task was configuring Chrony across all three virtual machines.

Chrony is a service used to synchronize system clocks with network time sources.

It uses NTP (Network Time Protocol) to obtain accurate time from network servers.

NTP pools are groups of time servers that provide time synchronization. Instead of relying on a single fixed server, Chrony can use multiple sources from a pool.

The Ubuntu servers already had Ubuntu-provided NTP pool entries in their Chrony configuration. The objective of this exercise was to add another NTP pool while preserving the existing Ubuntu pool configuration.

The pool directive tells Chrony to use a pool of time servers. The iburst option helps Chrony establish synchronization more quickly when initially contacting a source.

The maxsources option was also discussed. It specifies the maximum number of sources Chrony can select from a particular pool. It is optional, and Chrony uses a default of four when it is omitted.

Another important distinction is that the existing Ubuntu sources use NTS, whereas the additional Bangladesh pool entry was configured as ordinary NTP. The nts option should not be added to a pool unless the selected time servers support Network Time Security.
## Different Approaches to Adding NTP Pools
During the Chrony exercise, several Ansible modules were considered for adding new pool entries to the existing configuration file.

The first approach used was blockinfile.

The blockinfile module inserts or manages a group of lines inside a file. It uses marker comments to identify the block it manages.

For example, a custom marker can produce comments such as BEGIN pools added by me and END pools added by me.

This makes it easy for Ansible to identify the block during subsequent executions.

However, when the custom marker was removed from the task, Ansible started using its default marker, ANSIBLE MANAGED BLOCK.

This resulted in two separate blocks appearing in the configuration file.

The reason was that Ansible identifies blocks using their marker comments. Changing the marker does not automatically make Ansible recognize an older block created with a different marker.

This taught an important lesson: changing an Ansible task does not automatically undo changes made by an earlier version of that task. Previously inserted configuration must be removed or managed explicitly.

The second approach used was lineinfile.

The lineinfile module is designed to ensure that a particular line exists in a file.

Unlike blockinfile, it does not insert marker comments around the line.

For this project, lineinfile was ultimately selected because the requirement was simply to add one or a few NTP pool entries while leaving the existing Ubuntu configuration untouched.

When multiple entries are needed, lineinfile can be combined with a loop. Ansible checks each line individually and adds only the lines that are missing.

template and copy modules can also be used for the work. The template module generates a configuration file using a template, while copy transfers a prepared file to the managed node.

Both approaches are useful when Ansible is expected to manage the complete destination file. However, they are not the preferred options when the goal is only to add a line without replacing existing configuration.
## Understanding Idempotency and Change Reporting
One of the confusing issues during the project was that Ansible sometimes reported ok instead of changed, even when the playbook contained a task intended to add a new configuration entry.

This behavior is related to idempotency. Idempotency means that running the same automation repeatedly should produce the desired state without making unnecessary changes.

For example, when using lineinfile, Ansible checks whether the exact line already exists. If the line is missing, Ansible adds it and reports changed.
If the line already exists, Ansible leaves the file untouched and reports ok.

This is expected behavior and is one of the main advantages of Ansible.

The same concept applies to installing Chrony using state: present. If Chrony is already installed, Ansible does not reinstall it unnecessarily.

The three main status indicators are:
- ok means the task completed successfully and no change was required.
- changed means Ansible modified something.
- failed means the task encountered an error.
A successful playbook does not need to report changed every time it runs.

Another issue encountered was that read-only commands executed through the Ansible command module sometimes appeared as CHANGED. This happens because the command module reports changed by default unless told otherwise.
For read-only checks inside a playbook, changed_when: false can be used to prevent misleading change reports.
## Chrony Service Management
The Chrony playbook performs three main operations.

First, it ensures that Chrony is installed using the ansible.builtin.apt module and state: present.

Second, it adds the required NTP pool entry using ansible.builtin.lineinfile.

If the configuration changes, the task notifies the Chrony restart handler.

Third, it ensures that the Chrony service is running and enabled at system startup using the ansible.builtin.systemd module.

The state: started option ensures that the service is running, while enabled: true ensures that it starts automatically when the system boots.

The handler only restarts Chrony when the configuration task reports a change. This avoids unnecessary service restarts during repeated playbook executions.
## SSH Password and Become Password
SSH password is used to authenticate Ansible when connecting to a managed node through SSH. Server 2 is accessed using the Linux account ansibleuser1, while Server 3 is accessed using ansibleuser2.

The -k or --ask-pass option tells Ansible to prompt for the SSH login password. Server 1 uses a local Ansible connection, so it does not require an SSH password for Ansible to communicate with itself.

The become password serves a different purpose. When a playbook uses become: true, Ansible attempts to execute tasks with elevated privileges, usually through sudo.

For example, installing Chrony or modifying a system configuration file requires administrator privileges.

The -K or --ask-become-pass option tells Ansible to prompt for the password required by sudo.

The SSH password and become password may be identical if the same password was configured for both purposes.

Both passwords are requested again when running a new playbook command because Ansible does not automatically retain them between executions.

Two common ways to avoid repeated prompts are SSH key authentication and appropriately configured passwordless sudo.

SSH keys remove the need to enter an SSH account password for every connection. Passwordless sudo can remove the need for a become password, but it should be configured carefully and only for accounts that require it.

## Verification and Testing
systemctl is-active chrony command checks whether the Chrony service is currently running.

chronyc sources -v command displays the available time sources and their status.

chronyc tracking command displays information about Chrony's synchronization state.

In the chronyc sources -v output, ^* identifies the source currently selected by Chrony. The ^+ indicator identifies another acceptable source.

In the chronyc tracking output, Leap status: Normal is a useful indication that Chrony considers the system synchronized.

The next verification step for the additional Bangladesh pool is to confirm that the new source appears in Chrony's source list after the configuration has been applied.
