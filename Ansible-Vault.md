To encrypt decrypt ansible playbook etc

1. Encrypt playbook

ansible-vault create playbook.yml

2. Edit vault file

ansible-vault edit playbook.yml

3. Decrypt file

ansible-vault decrypt playbook.yml

4. run ansible playbook with vault

ansible-playbook paybook.yml --ask-vault-pass