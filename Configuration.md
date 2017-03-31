Gopherbot is designed to be highly and flexibly configured, putting a lot of functionality in the hands of
a system administrator who may be deploying plugins written by a third party or someone else in the organization.

Table of Contents
=================

  * [Configuration directories and configuration file precedence](#configuration-directories-and-configuration-file-precedence)
  * [Primary configuration file, gopherbot\.yaml](#primary-configuration-file-gopherbotyaml)
    * [Configuration Directives](#configuration-directives)
      * [AdminContact, Name and Alias](#admincontact-name-and-alias)
      * [Email and MailConfig](#email-and-mailconfig)
      * [Connection Protocol](#connection-protocol)
      * [Brain](#brain)
      * [AdminUsers, IgnoreUsers, and Elevation](#adminusers-ignoreusers-and-elevation)
      * [DefaultChannels and JoinChannels](#defaultchannels-and-joinchannels)
      * [ExternalPlugins](#externalplugins)
      * [LocalPort and LogLevel](#localport-and-loglevel)

# Configuration directories and configuration file precedence

Gopherbot's configuration file loading is designed around installation where credentials and other per-robot variables are configured in the **install directory**, and plugins, additional libraries, and common configuration reside in a **local config directory**, which is likely a git repository. A standard Linux install with a configuration management tool would unzip the archive in /opt/gopherbot and set e.g. the Slack Token in /opt/gopherbot/conf/gopherbot.yaml. Local configuration might be in /usr/local/etc/gopherbot, and external
plugins to load would be defined in /usr/local/etc/gopherbot/conf/gopherbot.yaml. On Windows, the install directory would normally be C:\Program Files\Gopherbot, and the configuration directory would be in C:\Windows\gopherbot.

# Primary configuration file, gopherbot.yaml
The robot's core configuration is obtained by simply loading conf/gopherbot.yaml from the **install directory** first, then the **local config directory**, overwriting top-level items in the process.

## Configuration Directives
Note that some of this information is also available as comments in the distributed conf/gopherbot.yaml

### AdminContact, Name and Alias
```yaml
AdminContact: Joe Admin, <sysadmin@my.org>
Name: Robbie Robot
Alias: ";"
```
Admin contact and Name are informational only, provided to users who ask for help. Note that you needn't specify <code>Name</code> for Slack - the robot will automatically obtain the name configured for the integration. The
alias can be used as shorthand for the robot's handle when addressing commands to the robot in a channel.

### Email and MailConfig
```yaml
Email: Robbie.Robot@my.org
MailConfig:
  Mailhost: smtp.my.org:25
  Authtype: plain # or 'none'
  User: robot
  Password: itsasecret
```
Email is informational, but required for the robot to be able to send email.

### Connection Protocol
```yaml
Protocol: slack
ProtocolConfig:
  SlackToken: "xoxb-forgetitmackimnotputtingmytokenhere"
  MaxMessageSplit: 2
```
Currently the only connector plugin is for Slack. Whenever a plugin sends a very long message (longer than the
Slack maximum length), the slack connector will automatically break the message up into shorter messages;
MaxMessageSplit determines the maximum number to split a message into before truncating.

### Brain
```yaml
Brain: file
BrainConfig:
  BrainDirectory: brain
```
Gopherbot ships with a simple file-based brain, with pluggable support for creating e.g. a redis based brain.
The BrainDirectory can be given as an absolute path or as a sub-directory of the local config directory.

### AdminUsers, IgnoreUsers, and Elevation
```yaml
AdminUsers: [ 'alicek', 'bobj' ]
IgnoreUsers: [ 'danl', 'otherbot' ]
ElevateMethod: topt
ElevateConfig:
  TimeoutSeconds: 3600
  TimeoutType: idle
```
Users listed as admins have access to builtin administrative commands for viewing logs, changing log level,
reloading and terminating the robot. The robot will never respond to users listed in IgnoreUsers.

Individual commands can be configured to require elevation, normally requiring the user to provide some variety of MFA token before completing the command. More information on
elevation is in [Configuring Elevation](Elevation.md).

### DefaultChannels and JoinChannels
```yaml
DefaultChannels: [ 'general', 'random' ]
JoinChannels: [ 'security', 'infrastructure', 'lunch' ]
```
DefaultChannels specify which channels a plugin will be active in if the plugin doesn't explicitly list it's
channels. JoinChannels specify the channels the robot will try to join when logging in (though this isn't
supported in the Slack connector).

### ExternalPlugins
```yaml
ExternalPlugins:
- Name: rubydemo
  Path: plugins/rubydemo
- Name: psdemo
  Path: plugins/psdemo.ps1
```
Most Gopherbot command plugins ship as single script files for any of several scripting languages. Installing
a new plugin only entails copying the plugin to an appropriate plugin directory (e.g. <config dir>/plugins/) and
listing the plugin in the robot's ExternalPlugins.

### LocalPort and LogLevel
```yaml
LocalPort: 8880
LogLevel: info
```
Gopherbot command plugins communicate with the gopherbot process via JSON over http on a localhost port. The
port to use is configured with LocalPort. LogLevel specifies the initial logging level for the robot, one of error, warn, info, debug, or trace. The log level can also be adjusted on the fly by an administrator. Note that
on Windows, debug and trace logging is only available in immediate mode during plugin development.
