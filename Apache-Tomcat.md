# Apache Tomcat
The Apache Tomcat is a Java application server, and it is an open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies. Apache Tomcat software powers numerous large-scale, mission-critical web applications across a diverse range of industries and organizations.

Multiple versions of Tomcat is actively in use right now. Kurian supports versions 9 and 10 with Java 8 as the runtime JVM. The `tomcat` service is configured to be managed using systemd on Linux platforms where systemd support is available.

Users of Tomcat 10 onwards should be aware that, as a result of the move from Java EE to Jakarta EE as part of the transfer of Java EE to the Eclipse Foundation, the primary package for all implemented APIs has changed from javax.* to jakarta.*. This will almost certainly require code changes to enable applications to migrate from Tomcat 9 and earlier to Tomcat 10 and later.

Refer Tomcat official documentation at https://tomcat.apache.org/index.html for details.      

# Features
- Fully configured service that is available for deploying Java applications when the EC2 node is up and running.
- The AMI is built using patched operating system and production grade. 
- No custom configuration and so it is easy to do any additional configuration needed for a specific environment.

# How It Works
- When an EC2 node spun up from this AMI, Nexus Repository Manager would be up and running on port 8081 over HTTP.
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
- [Apache Tomcat 10 AMI for Amazon Linux 2018]()
- [Apache Tomcat 10 AMI for Amazon Linux 2]()
- [Apache Tomcat 10 AMI for CentOS 7]()
- [Apache Tomcat 10 AMI for CentOS 8]() 
- [Apache Tomcat 10 AMI for Red Hat Enterprise Linux 7]()
- [Apache Tomcat 10 AMI for Red Hat Enterprise Linux 8]()
- [Apache Tomcat 10 AMI for Fedora 31]()
- [Apache Tomcat 10 AMI for Debian 10]()
- [Apache Tomcat 10 AMI for Ubuntu 16.04]()
- [Apache Tomcat 10 AMI for Ubuntu 18.04]()
- [Apache Tomcat 10 AMI for Ubuntu 20.04]()
- [Apache Tomcat 10 AMI for openSUSE Leap 15.2]()
- [Apache Tomcat 10 AMI for SUSE Linux Enterprise Server 12 SP5]()
- [Apache Tomcat 10 AMI for SUSE Linux Enterprise Server 15 SP2]()

# Configuration
- When an EC2 node spun up from this AMI, Nexus Repository Manager would be up and running on port 8081 over HTTP.
- The admin password is stored in `/opt/nexus/sonatype-work/nexus3/admin.password`. SSH into the node and get that password.
- Access the user interface using the URL `http://EC2-NODE-IP:8081`. Login as `admin` using the password obtained in the last step. An overview of the interface is available here https://help.sonatype.com/repomanager3/user-interface/user-interface-overview.
- Create the needed repositories. Guidelines are available at https://help.sonatype.com/repomanager3/repository-management.
- If the access on port 8081 is not feasible for some reason or if you like to HTTPS support plan to set up a reverse proxy following directions here https://help.sonatype.com/repomanager3/installation/run-behind-a-reverse-proxy. For this you also need point a CNAME, such as repository.mycompany.com, to the instance.
- To configure a private Docker registry follow directions here https://help.sonatype.com/repomanager3/formats/docker-registry.
- To add this instance as the repository server to a CI/CD pipeline you also need to implement a plugin on the build platform, such as `Nexus Platform Plugin` to Jenkins. Details can be found here https://help.sonatype.com/integrations/nexus-and-continuous-integration/nexus-platform-plugin-for-jenkins.  

# Unsupported Configurations
Kurian releases latest, stable versions of open source software on popular Linux distributions. If you need a configuration that is not currently available in marketplace, send us your requirements to contact@kurianinc.us. Please include the following info in the email:
- Name of Software to be on the AMI with version numbers.
- Linux distribution and the version.
- The EC2 instance type you plan to spin up from the AMI (optional).

# Upgrade
Follow Sonatype documentation if you are using this EC2 instance for migrating an old instance of Nexus Repository to it.

# Maintenance and Troubleshooting
- The Nexus Repository Manager service is `nexus`, and it can be managed using a standard options available for a Linux service.
- The application can be maintained following the official documents.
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
