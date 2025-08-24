Welcome to the ansible-role-environmentconfig wiki!

## Expected base code
```yaml
---
- name: Execution details of ansible
  ansible.builtin.debug:
    msg: "Executing as {{ ansible_user_id }} in server {{ ansible_hostname }}"

- name: Ensure to create user
  include_tasks: createuser.yml

- name: Ensure to configure SSH
  include_tasks: sshconfig.yml

- name: Ensure to create directory structure
  include_tasks: pathconfig.yml

- name: Ensure to grant permissions
  include_tasks: perms.yml
```