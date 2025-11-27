# Trellis Basic Auth

Adds HTTP Basic Authentication to Trellis WordPress sites using Nginx.

## Installation

Add this role to your `galaxy.yml`:
```yaml
- name: trellis-basic-auth
  src: https://github.com/elbesoft/trellis-basic-auth
  version: main
```

Install the role:
```bash
cd trellis
ansible-galaxy install -r galaxy.yml --force
```

## Usage

### 1. Include the role in your server.yml

Edit `trellis/server.yml` and add the role after `wordpress-setup`:
```yaml
- name: WordPress Server
  hosts: web
  roles:
    # ... existing roles ...
    - { role: wordpress-setup, tags: [wordpress, wordpress-setup] }
    - { role: trellis-basic-auth, tags: [wordpress, wordpress-setup, basic-auth] }
```

### 2. Configure basic auth in wordpress_sites.yml

In `group_vars/staging/wordpress_sites.yml`:
```yaml
wordpress_sites:
  example.com:
    # ... existing configuration ...
    
    # Enable basic authentication
    basic_auth: true
    basic_auth_users:
      - name: client
        password: "{{ vault_basic_auth_password }}"
      - name: admin
        password: "{{ vault_basic_auth_admin_password }}"
```

### 3. Add passwords to vault

In `group_vars/staging/vault.yml`:
```yaml
vault_basic_auth_password: "your-secure-password"
vault_basic_auth_admin_password: "your-admin-password"
```

Encrypt with:
```bash
ansible-vault encrypt group_vars/staging/vault.yml
```

### 4. Provision your server
```bash
trellis provision staging
```

## Configuration Options

- `basic_auth`: `true` or `false` - Enable/disable basic authentication
- `basic_auth_users`: List of users with `name` and `password` keys

## How it works

- Creates an `.htpasswd` file using `openssl` (no extra dependencies)
- Adds Nginx configuration to require authentication
- Works per-site and per-environment
- Passwords are hashed using APR1-MD5

## To disable

Set `basic_auth: false` and re-provision.

## License

MIT