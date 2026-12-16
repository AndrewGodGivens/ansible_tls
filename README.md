## Credits

Based on the role by [sorrowless](https://github.com/sorrowless).

# sbog/tls

[![Build Status](https://travis-ci.com/sorrowless/ansible_tls.svg?branch=master)](https://travis-ci.com/sorrowless/ansible_tls)
[![Ansible Role](https://img.shields.io/ansible/role/32852)](https://galaxy.ansible.com/sorrowless/tls)
[![Ansible Quality Score](https://img.shields.io/ansible/quality/32852)](https://galaxy.ansible.com/sorrowless/tls)
[![Ansible Role](https://img.shields.io/ansible/role/d/32852)](https://galaxy.ansible.com/sorrowless/tls)
[![GitHub](https://img.shields.io/github/license/sorrowless/ansible_tls)](https://github.com/sorrowless/ansible_tls/blob/master/LICENSE)

Role to work with TLS certificates

## Requirements

Ansible 2.4+

## Role Variables

Role variables can be placed to a dictionary named `tls_group` for gropu vars
and `tls_host` for host vars. Host vars will override group ones. There is an
example for group vars:

```yaml
tls_group:
  # Types: local
  type: local
  local_src_key: false
  local_src_cert: false
  target_dir: /etc/ssl_certs
  target_key_name: private.pem
  target_cert_name: fullchain.pem
```

See `defaults/main.yml` for all settings.

## Wildcard certificates with Cloudflare DNS

Append an entry to the existing `tls_host` list. Keep all existing certificates
in the list because `tls_clear_old_configs` defaults to true. Store the token
in Ansible Vault and limit its DNS edit permissions to the required zone.
acme.sh saves the credentials on the host for unattended renewal. Protect its
root-owned configuration and backups.

```yaml
tls_host:
  - type: acme
    target_cert_name: cert.pem
    acme_account_email: ops@example.org
    acme_challenge: dns
    acme_ch_dns_type: dns_cf
    acme_ch_dns_vars:
      CF_Token: "{{ vault_cloudflare_token }}"
      CF_Account_ID: "{{ cloudflare_account_id }}"
      CF_Zone_ID: "{{ cloudflare_zone_id }}"
    acme_domains:
      - example.org
      - '*.example.org'
    acme_hooks: true
    acme_pre_hook: ''
    acme_post_hook: 'nginx -t && systemctl reload nginx'
```

Quote the wildcard in YAML. It covers one level below the domain. Include
the apex separately if needed. The first name determines the certificate
directory and renewal job. The example writes `fullchain.pem` and `private.pem`
under `/etc/ssl_certs/example.org/`. For a separate wildcard-only certificate,
use `acme_domains: ['*.example.org']` and `/etc/ssl_certs/wildcard_example.org/`.
Avoid repeating a first name on one host. Set `acme_hooks: false` if nginx
is not installed. Point nginx to the deployed files separately.

Run the offline test from the role directory with
`ansible-playbook -i localhost, tests/wildcard.yml`.

## Dependencies

None

## Example Playbook

```yaml
- name: Place needed TLS keypairs to the right places
  hosts: tls
  remote_user: root

  roles:
    - tls
```

## License

Apache 2.0

## Author Information

This role was created by [Stan Bogatkin](https://sbog.ru).
