# Postfix Mail Relay

The purpose of this project is to automate the configuration of a RHEL10 Postfix relay with a Dovecot authentication backend using Ansible.

## Configuring the Server

The `main.cf` configuration file is defined using `group_vars/all/all.yml` in `postfix_global_defaults` and the host firewall is configured at `group_vars/all/all.yml` in `firewall`.

Use the command below at the root of this repository on a control node to run the playbook.
`ansible-playbook -i <env>/hosts.yml playbook.yml`

### Environment Overrides

Each env directory will has its own group\_vars for environment specific overrides. 

```
postfix_env_overrides:
  mydomain: "domain.org"
  myhostname: "postfix"
  smtpd_tls_key_file: /etc/ssl/postfix/private/postfix.key
  smtpd_tls_cert_file: /etc/ssl/postfix/certs/postfix.cer
```

### Rotating TLS Keys and Certificates

The Postfix submission service is configured to use TLS for encryption in transit, keys and certificates are stored in `/home/ansible/tls`. Replace old keys and certs with new ones and run the playbook to copy the files to `/etc/ssl/postfix/private` and `/etc/ssl/postfix/certs` on the postfix server.

### Configuring Clients 

Clients should be configured to send outbound mail to the postfix server on port 587 and will need to supply the smtp username and password which is a regular system account.

