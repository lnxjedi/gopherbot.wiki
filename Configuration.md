Gopherbot is designed to be highly and flexibly configured, putting a lot of functionality in the hands of
a system administrator who may be deploying plugins written by a third party or someone else in the organization.

# Configuration directories and configuration file precedence

Gopherbot's configuration file loading is designed around installation where credentials and other per-robot variables are configured in the **install directory**, and plugins, additional libraries, and common configuration reside in a **local config directory**, which is likely a git repository. A standard Linux install with a configuration management tool would unzip the archive in /opt/gopherbot and set e.g. the Slack Token in /opt/gopherbot/conf/gopherbot.yaml. Local configuration might be in /usr/local/etc/gopherbot, and external
plugins to load would be defined in /usr/local/etc/gopherbot/conf/gopherbot.yaml. On Windows, the install directory would normally be C:\Program Files\Gopherbot, and the configuration directory would be in C:\Windows\gopherbot.

# Primary configuration file, gopherbot.yaml
The robot's core configuration is obtained by simply loading conf/gopherbot.yaml from the **install directory** first, then the **local config directory**, overwriting top-level items in the process.

## Configuration Directives
Note that some of this information is also available as comments in the distributed conf/gopherbot.yaml

### AdminContact
```yaml
AdminContact: Joe Admin, <sysadmin@my.org>
```
Informational only, provided to users who ask for help.

### Email and MailConfig
```yaml
Email: Robbie.Robot@my.org
MailConfig:
  Mailhost: smtp.my.org:25
  Authtype: plain # or 'none'
  User: robot
  Password: itsasecret
```
