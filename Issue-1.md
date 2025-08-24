## Issues 1

```yaml
  fatal: [instance]: FAILED! => {"changed": false, "module_stderr": "sudo: PAM account management error: Authentication service cannot retrieve authentication info\nsudo: a password is required\n", "module_stdout": "", "msg": "MODULE FAILURE: No start of json char found\nSee stdout/stderr for the exact error", "rc": 1}
```

## Solution


Run below command in the docker image
```
RUN sed -i -e 's/^\(Defaults\s*requiretty\)/#--- \1/' /etc/sudoers && \
    echo 'ALL ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers
```

or

```
RUN echo 'ALL ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers
```
or
```
RUN echo 'username ALL=(ALL) NOPASSWD: ALL' >> /etc/sudoers
```

or

```
```