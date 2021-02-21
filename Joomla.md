# Joomla! Content Management System
GitLab is a full-featured DevOps platform that can be used to manage all aspects from application development through build and deployment. The implementation of Git source code management (SCM) system is one of the main features among multiple features it offers out-of-the-box. GitLab has a community edition which is open-source and free, and a licensed enterprise edition that has extra features. This AMI contains the community edition.      

# Features
- Fully configured service that is available for deploying Java applications when the EC2 node is up and running.
- The AMI is built using patched operating system and production grade. 
- No custom configuration and so it is easy to do any additional configuration needed for a specific environment.

# Configuration
- When an EC2 node is spun up from this AMI, Tomcat service would be up and running on port 8080 over HTTP.
- Tomcat on this machine can be managed as a UNIX service as follows:
  * `$ sudo systemctl start|stop|status tomcat` # On platforms that support `systemd`
  * `$ sudo service tomcat start|stop|status` # On platforms that doesn't support `systemd`, mainly Amazon Linux 2018.
- Both `JAVA_HOME` and `CATALINA_HOME` are globally defined by having those set in `/etc/profile.d/set-tomcat-env.sh`. The locations of Java and Tomcat directories can be found from those settings on the target platform.  

# Unsupported Configurations
Kurian releases latest, stable versions of open source software on popular Linux distributions. If you need a configuration that is not currently available in marketplace, send us your requirements to contact@kurianinc.us. Please include the following info in the email:
- Name of Software to be on the AMI with version numbers.
- Linux distribution and the version.
- The EC2 instance type you plan to spin up from the AMI (optional).

# How It Works
- When an EC2 node spun up from this AMI, Tomcat would be up and running on port 8080 over HTTP.
- Additional configurations such as adding SSL encryption (access over HTTPS), reverse proxy and Docker registry can be set up following the official documentation. 

Click on the links below to take you to Amazon Marketplace for spinning up EC2 nodes.

## Tomcat 9
- [Apache Tomcat 9 AMI for Amazon Linux 2018]()
- [Apache Tomcat 9 AMI for Amazon Linux 2]()
- [Apache Tomcat 9 AMI for CentOS 7]()
- [Apache Tomcat 9 AMI for CentOS 8]() 
- [Apache Tomcat 9 AMI for Red Hat Enterprise Linux 7]()
- [Apache Tomcat 9 AMI for Red Hat Enterprise Linux 8]()
- [Apache Tomcat 9 AMI for Fedora 31]()
- [Apache Tomcat 9 AMI for Debian 10]()
- [Apache Tomcat 9 AMI for Ubuntu 16.04]()
- [Apache Tomcat 9 AMI for Ubuntu 18.04]()
- [Apache Tomcat 9 AMI for Ubuntu 20.04]()
- [Apache Tomcat 9 AMI for openSUSE Leap 15.2]()
- [Apache Tomcat 9 AMI for SUSE Linux Enterprise Server 12 SP5]()
- [Apache Tomcat 9 AMI for SUSE Linux Enterprise Server 15 SP2]()

## Tomcat 10
- [Apache Tomcat 10 AMI for Amazon Linux 2018](https://aws.amazon.com/marketplace/pp/B08WWSLGVD)
- [Apache Tomcat 10 AMI for Amazon Linux 2](https://aws.amazon.com/marketplace/pp/B08WX38LXF)
- [Apache Tomcat 10 AMI for CentOS 7](https://aws.amazon.com/marketplace/pp/B08WWMHQQ2)
- [Apache Tomcat 10 AMI for CentOS 8](https://aws.amazon.com/marketplace/pp/B08WXFFZ46) 
- [Apache Tomcat 10 AMI for Red Hat Enterprise Linux 7](https://aws.amazon.com/marketplace/pp/B08WRVGM69)
- [Apache Tomcat 10 AMI for Red Hat Enterprise Linux 8](https://aws.amazon.com/marketplace/pp/B08WX7FXRB)
- [Apache Tomcat 10 AMI for Fedora 31](https://aws.amazon.com/marketplace/pp/B08WWNM4PZ)
- [Apache Tomcat 10 AMI for Debian 10](https://aws.amazon.com/marketplace/pp/B08WRRFDCJ)
- [Apache Tomcat 10 AMI for Ubuntu 16.04](https://aws.amazon.com/marketplace/pp/B08WWRV9CY)
- [Apache Tomcat 10 AMI for Ubuntu 18.04](http://aws.amazon.com/marketplace/pp/B08WWNWXLH)
- [Apache Tomcat 10 AMI for Ubuntu 20.04](https://aws.amazon.com/marketplace/pp/B08WWXZ18V)
- [Apache Tomcat 10 AMI for openSUSE Leap 15.2]()
- [Apache Tomcat 10 AMI for SUSE Linux Enterprise Server 12 SP5](https://aws.amazon.com/marketplace/pp/B08WWG3B4Y)
- [Apache Tomcat 10 AMI for SUSE Linux Enterprise Server 15 SP2](https://aws.amazon.com/marketplace/pp/B08WWTZCWJ)

# Upgrade
Follow official Apache Tomcat documentation for upgrdes.

# Maintenance and Troubleshooting
- Kurian can help with configuring the application for your specific needs using this AMI. Contact us with details to contact@kurianinc.us

# Remote Access to EC2 Node

Following are the standard AWS defined users available for SSH when a node is provisioned:
- Amazon Linux: ec2-user
- Red Hat Linux: ec2-user
- SuSE Linux: ec2-user
- Fedora: fedora
- CentOS: centos
- Debian Linux: admin
- Ubuntu: ubuntu

# Release history
- 02/15/2021 - Initial release of version 10.0.2 on Debian 10, Ubuntu 16.04/18.04/20.04, Amazon Linux 2018/2, Fedora 31, CentOS 7.9/8.3, RHEL 7.9/8.3, SUSE 12.5/15.2, openSUSE Leap 15.2
