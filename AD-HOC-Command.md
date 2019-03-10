1. Check connectivity between servers.

    ansible <Hostgroup> -m ping

2. Copy file from source to destination

    ansible <hostgroup> -m copy -a "src=/etc/hosts dest=/tmp/hosts"

    ansible <hostgroup> -m copy -a "src=/etc/hosts dest=/tmp/hosts"

    ansible <hostgroup> -m file -a "dest=/tmp/shekhar.txt mode=600 owner=shekhar group=shekhar"

3. Reboot server

    ansible <hostgroup> -a "/sbin/reboot" -f 10

4. Managing Packages
 