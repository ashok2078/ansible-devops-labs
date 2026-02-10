## Features
- Installs nginx package
- Configures custom nginx port using variables
- Configures SELinux port access using `semanage`
- Deploys nginx configuration using Jinja2 template
- Creates `/health` endpoint for monitoring
- Uses handlers to restart nginx only when configuration changes
- Enables and starts nginx service automatically

## Requirements
- Ansible installed
- CentOS Stream / RHEL / Rocky / AlmaLinux
- Root access or sudo privileges

## Project Structure
```bash
ansible-nginx-role-lab/
├── hosts
├── site.yml
└── roles/
    └── nginx/
        ├── defaults/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── nginx.conf.j2


