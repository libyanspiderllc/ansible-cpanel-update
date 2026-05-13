# Ansible cPanel Update Playbook

This Ansible playbook is for safely and reliably updating the cPanel software.

## Features

- **Pre-Update Check**: Logs the current installed version of cPanel.
- **Long-Running Task Handling**: Uses Ansible's asynchronous execution to gracefully handle the `/scripts/upcp` process. Because this script can take a significant amount of time to complete, running it synchronously often leads to SSH connection timeouts and false failures.
- **Sanity Checking**: Validates that the update log (`/var/cpanel/updatelogs/last`) contains a success indicator (`Completed all updates`). This provides an extra layer of reassurance beyond a generic zero-exit-code.
- **Post-Update Verification**: Displays the newly installed cPanel version.

## Usage

1. **Inventory Configuration**: Add your server(s) to an inventory file (e.g., `hosts`).
2. **Execute**: Run the playbook (e.g., against `main.yml`):

   ```bash
   ansible-playbook main.yml -i hosts
   ```
