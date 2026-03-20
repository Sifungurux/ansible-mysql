MySQL Server
============

Installs and configures MySQL/MariaDB on RHEL 8/9 and Ubuntu/Debian. Handles root password hardening, anonymous user removal, database/user creation, and master/replica replication.

Requirements
------------

Ansible 2.14+. Requires the `community.mysql` collection:

```bash
ansible-galaxy collection install community.mysql
```

The Python MySQL client must be available on managed hosts — this is handled automatically by the `mysql_pkgs` variable in the OS-specific vars files (`python3-PyMySQL` on RedHat, `python3-pymysql` on Debian).

Role Variables
--------------

| Variable | Default | Description |
|---|---|---|
| `mysql_port` | `3306` | Port MySQL listens on |
| `mysql_bind_address` | `0.0.0.0` | Bind address |
| `mysql_root_db_pass` | `foobar` | Root password — **change this** |
| `mysql_auth_plugin` | `caching_sha2_password` | Auth plugin for root account. Use `mysql_native_password` for older clients that don't support SHA2. |
| `encoding` | `utf8` | Default database encoding |
| `mysql_sql_mode` | `STRICT_TRANS_TABLES,...` | SQL mode applied to server config |
| `mysql_db` | `[{name: foo}, {name: bar}]` | List of databases to create. Set to `none` to skip. Each entry supports `name` and `replicate` keys. |
| `mysql_users` | `[{name: benz, pass: foobar, priv: "*.*:ALL"}]` | List of users to create. Set to `none` to skip. Each entry supports `name`, `pass`, `priv`, and `host` keys. |
| `mysql_repl_user` | `[{name: repl, pass: foobar}]` | Replication user credentials |
| `mysql_repl_role` | `master` | Role in replication: `master` or `slave` |
| `mysql_repl_master` | — | Hostname of the primary (required when `mysql_repl_role: slave`) |
| `mysql_db_id` | `7` | Unique server ID (required for replication) |

Examples
--------

**Install MySQL, set root password, no databases or users:**

```yaml
- hosts: all
  roles:
    - role: ansible-mysql
      mysql_root_db_pass: secretpassword
      mysql_db: none
      mysql_users: none
```

**Install MySQL with databases and users:**

```yaml
- hosts: all
  roles:
    - role: ansible-mysql
      mysql_root_db_pass: secretpassword
      mysql_db:
        - name: appdb
        - name: analyticsdb
      mysql_users:
        - name: appuser
          pass: apppass
          priv: "appdb.*:ALL"
```

**Master/replica replication setup:**

```yaml
- hosts: primary
  roles:
    - role: ansible-mysql
      mysql_root_db_pass: secretpassword
      mysql_db:
        - name: appdb
          replicate: yes
      mysql_repl_user:
        - name: repl
          pass: replpass
      mysql_db_id: 1

- hosts: replica
  roles:
    - role: ansible-mysql
      mysql_root_db_pass: secretpassword
      mysql_db: none
      mysql_users: none
      mysql_repl_role: slave
      mysql_repl_master: primary-hostname
      mysql_repl_user:
        - name: repl
          pass: replpass
      mysql_db_id: 2
```

> Note: The primary host must be configured and have facts gathered before the replica task runs. Replication setup assumes a fresh database with no existing data.

License
-------

BSD
