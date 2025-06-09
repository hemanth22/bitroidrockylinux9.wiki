user creation using ansible

```
---
- name: Create bitroidapps user and group
  hosts: localhost
  tasks:

    - name: Create group 'bitroidapps'
      ansible.builtin.group:
        name: bitroidapps
        state: present

    - name: Create user 'bitroidapps' with home and bash shell
      ansible.builtin.user:
        name: bitroidapps
        group: bitroidapps
        home: /bitroidapps
        shell: /bin/bash
        state: present
        create_home: true
```
Create a password

```
passwd bitroidapps
```