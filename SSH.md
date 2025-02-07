Secure Shell or SSH is a secure command line remote access tool. To use it on Bash or PowerShell run `ssh username@ipaddress`.
## Key Based Authentication
SSH allows you to authenticate with RSA keys instead of a password if desired.
### ssh-keygen
`ssh-keygen` Will generate RSA Authentication keys for SSH. Run it on the system that is accessING the remote server.
### ssh-copy-id
Once keys are created, send them to the remote server by running `ssh-copy-id user@ipaddress` 