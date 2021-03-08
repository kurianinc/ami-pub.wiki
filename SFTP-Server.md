# Introduction

SFTP Server by Kurian is based on the OpenSSH Server platform and it is configured as a secured, robust FTP server for any file transfer requirements. The AMI is shipped with a default FTP user but any number of users can be created as needed. This server is an excellent and secured choice for allowing both internal and external users to transfer files.


# Supported platforms

Following distributions and versions of AMIs are available on AWS Marketplace:

- [Postfix Mail Server for Debian Linux 10]()
- [Postfix Mail Server for Amazon Linux 2018]()
- [Postfix Mail Server for Amazon Linux 2]()
- [Postfix Mail Server for Ubuntu 16.04]()
- [Postfix Mail Server for Ubuntu 18.04]()
- [Postfix Mail Server for Ubuntu 20.04]()
- [Postfix Mail Server for CentOS 7]()
- [Postfix Mail Server for CentOS 8]()
- [Postfix Mail Server for Red Hat Enterprise Linux 7]()
- [Postfix Mail Server for Red Hat Enterprise Linux 8]()
- [Postfix Mail Server for Fedora 31]()
- [Postfix Mail Server for SUSE Linux 12]()
- [Postfix Mail Server for SUSE Linux 15]()
- [Postfix Mail Server for openSUSE Linux Leap 15.2]()

# Unsupported Configurations

Kurian releases latest, stable versions of open source software on popular Linux distributions. If you need a configuration that is not currently available in marketplace, send us your requirements to contact@kurianinc.us. Please include the following info in the email:
- Name of Software to be on the AMI with version numbers.
- Linux distribution and the version.
- The EC2 instance type you plan to spin up from the AMI (optional).

# Configuration

- SSH into the new EC2 instance as user specific to the operating system. See `Remote Access to EC2 Node` below to see the users listed.
- The Postfix service can be managed using the systemd command `sudo systemctl start|stop|status postfix`. The service will be up and running when the node is ready. The service can also be managed using postfix commands: `postfix start|stop|status`.
- After the EC2 node is spun up refer the Postfix documentation for setting it up. Kurian also provides professional services to configure mail or MTA services for any AWS environment based on this AMI.

# Upgrade

- Move existing Postfix configurations to a new instance and restart the `postfix` service.
- To upgrade to a new version of Postfix, spin up a new host with that version and move the configurations to that host. In place upgrade is not recommended unless it's not used in production.

# Maintenance and Troubleshooting

Kurian can help with configuring Jenkins for your specific needs. Contact us with details to contact@kurianinc.us

# Remote Access to EC2 Node

Following are the standard AWS defined users available when a node is provisioned:
- Amazon Linux: ec2-user
- Red Hat Linux: ec2-user
- SuSE Linux: ec2-user
- Fedora: fedora
- CentOS: centos
- Debian Linux: admin
- Ubuntu: ubuntu
