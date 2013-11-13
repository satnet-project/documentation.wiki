* Packages required:
    * slapd (OpenLDAP daemon)
    * ldap-account-manager (LAM web UI).
    * apache2.2
    * mysql-server
* Install with:
```bash
apt-get update && apt-get dist-upgrade
apt-get install slapd ldap-account-manager mysql-server apache2.2
```
* Default configuration permits web access through the following url:
```bash
http://localhost/lam
```
