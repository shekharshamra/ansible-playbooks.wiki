Ansible Roles:-
Roles are ways of automatically loading certain vars_files, tasks, and handlers based on a known file structure. Grouping content by roles also allows easy sharing of roles with other users

Role Directory Structure
[root@ansible ~]# ansible-galaxy init /etc/ansible/roles/apache --offline
- /etc/ansible/roles/apache was created successfully

[root@ansible ~]# cd /etc/ansible/roles/apache