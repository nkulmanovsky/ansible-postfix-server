# Postfix Mail Relay

The purpose of this project is to automate the configuration of a RHEL10 Postfix relay with a Dovecot authentication backend using Ansible.

## Configuring the Server

The `main.cf` configuration file is defined using `group\\\\\\\_vars/all/all.yml` in postfix\_global\_defaults and the host firewall is configured at `group\\\\\\\_vars/all/all.yml` in firewall.

Use the command below at the root of this repository on a control node to run the playbook.
`ansible-playbook -i <env>/hosts.yml playbook.yml`

### Environment Overrides

Each env directory will has its own group\_vars for environment specific overrides. 

```
postfix\\\\\\\_env\\\\\\\_overrides:
  mydomain: "domain.org"
  myhostname: "postfix"
  smtpd\\\\\\\_tls\\\\\\\_key\\\\\\\_file: /etc/ssl/postfix/private/postfix.key
  smtpd\\\\\\\_tls\\\\\\\_cert\\\\\\\_file: /etc/ssl/postfix/certs/postfix.cer
```

### Rotating TLS Keys and Certificates

The Postfix submission service is configured to use TLS for encryption in transit, keys and certificates are stored in `/home/ansible/tls`. Replace old keys and certs with new ones and run the playbook to copy the files to `/etc/ssl/postfix/private` and `/etc/ssl/postfix/certs` on the postfix server.

### Configuring Clients 

Clients should be configured to send outbound mail to postfix-server-hostname:587 and will need to supply the smtp username and password.

