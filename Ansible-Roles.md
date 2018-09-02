Ansible Roles:-
Roles are ways of automatically loading certain vars_files, tasks, and handlers based on a known file structure. Grouping content by roles also allows easy sharing of roles with other users

Role Directory Structure
[root@ansible ~]# ansible-galaxy init /etc/ansible/roles/apache --offline
- /etc/ansible/roles/apache was created successfully
[root@ansible ~]# cd /etc/ansible/roles/apache
[root@ansible apache]# ls -ltr
total 4
-rw-r--r--. 1 root root 1328 Sep  2 10:47 README.md
drwxr-xr-x. 2 root root    6 Sep  2 10:47 templates
drwxr-xr-x. 2 root root    6 Sep  2 10:47 files
drwxr-xr-x. 2 root root   22 Sep  2 10:47 defaults
drwxr-xr-x. 2 root root   22 Sep  2 10:47 handlers
drwxr-xr-x. 2 root root   22 Sep  2 10:47 meta
drwxr-xr-x. 2 root root   22 Sep  2 10:47 tasks
drwxr-xr-x. 2 root root   39 Sep  2 10:47 tests
drwxr-xr-x. 2 root root   22 Sep  2 10:47 vars
[root@ansible apache]#