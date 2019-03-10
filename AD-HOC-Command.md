1. Copy file from source to destination

ansible <hostgroup> -m copy -a "src=/etc/hosts dest=/tmp/hosts"
ansible <hostgroup> -m copy -a "src=/etc/hosts dest=/tmp/hosts"
ansible <hostgroup> -m file -a "dest=/tmp/shekhar.txt mode=600 owner=shekhar group=shekhar"

2. Reboot server

ansible <hostgroup> -a "/sbin/reboot" -f 10
