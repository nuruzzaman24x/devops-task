# Ansible: server hardening + health script deployment

Applies basic security hardening and installs `scripts/system_health.sh` as a
recurring systemd timer on a target server (e.g. the EC2 instance from `terraform/`).

## What it does

- Installs and enables `unattended-upgrades` for automatic security patches.
- Disables SSH root login and password authentication (key-only access).
- Installs and enables `ufw`, allowing only SSH (22) and the app port (8080),
  denying everything else by default.
- Copies `scripts/system_health.sh` to `/usr/local/bin/`.
- Installs a systemd service + timer that runs it every 5 minutes, logging to
  `/var/log/health_log.txt`.

## Usage

1. Add the target host to `ansible/inventory.ini`:
   ```ini
   [devops_servers]
   54.123.45.67 ansible_user=ec2-user
   ```
2. Install the one external collection this playbook uses:
   ```bash
   ansible-galaxy collection install community.general
   ```
3. Run it:
   ```bash
   ansible-playbook ansible/playbook.yml -i ansible/inventory.ini
   ```

Syntax-only check (no target host needed):
```bash
ansible-playbook ansible/playbook.yml -i ansible/inventory.ini --syntax-check
```

## Notes

- Idempotent: running it again makes no changes if the server is already
  in the desired state.
- This is a bonus addition alongside Terraform (which provisions the EC2
  instance) and the Terraform `user_data.sh.tftpl` bootstrap script (which
  installs Docker). Ansible here focuses on hardening and the health check,
  and can be re-run independently at any time without recreating the instance.
