# WireGuard LXC

The `Update WireGuard LXC` Gitea Actions workflow runs weekly on Sunday at
05:00 UTC and can also be started manually. It calls the shared Ansible workflow
to patch Debian/Ubuntu packages and run `sudo update` for the Proxmox community
script installation.

Configure the `DEPLOY_HOST` repository variable and the `SSH_PRIVATE_KEY` and
`DEPLOY_KNOWN_HOSTS` repository secrets. Set `SSH_PRIVATE_KEY_PASSPHRASE` too
if the key is encrypted. The LXC must accept SSH as `deploy`, with Python 3,
APT, and passwordless sudo available. The `deploy` account needs permission to
run `sudo update`.
