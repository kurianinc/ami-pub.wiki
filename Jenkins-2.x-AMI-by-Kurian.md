# Jenkins Automation Server

Jenkins has been used for various DevOps automation tasks mainly build, CI/CD and deployment

When an AWS EC2 node is spun up using Kurian’s Jenkins AMI, Jenkins automation server is up & running and fully functional, with all the important plugins, latest version of JDK and C/C++ compilers. You can start setting up build jobs on the preconfigured Jenkins CI platform right away.

All the necessary dependent software, mainly OpenJDK, have been baked into the AMI, pre-installed and configured.

# Features

- The AMI  has latest Jenkins Continuous Integration platform pre-installed and configured, with the dependent applications.
- The AMI has all the important plugins preinstalled.
- The AMI has Oracle JDK 1.8, gcc and g++ compilers, and AWS CLI preinstalled.

# How It Works

Jenkins is a Java based application and usual steps are the following, but, it can differ depending on the target OS platform:

- Install OpenJDK.
- Install Jenkins package.

Though the above steps are not very hard, it requires some technical skills to get everything right for Jenkins to be up and running. Also, it requires many plugins to be usable in a real-life development environment.

The Kurian’s AMI comes with  all the above steps baked in, so the EC2 node spun up from it will be usable from the get-go.

# Supported Platforms

Click on the links below to take you to Amazon Marketplace for spinning up EC2 nodes.

- [Jenkins-2.19.2 for Amazon Linux 2016.09.0](https://aws.amazon.com/marketplace/pp/B01MXMY5Z0/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.1 for Amazon Linux 2017.03.0](https://aws.amazon.com/marketplace/pp/B072BN6ZC9/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.1 for CentOS 7](https://aws.amazon.com/marketplace/pp/B071NSGP9T/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.1 for Red Hat Linux 7.3](https://aws.amazon.com/marketplace/pp/B072F7T2W7/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.1 for Fedora 23](https://aws.amazon.com/marketplace/pp/B072F6XW3Y/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.2 for Debian 8 Jessie](https://aws.amazon.com/marketplace/pp/B072PCPR7Q/ref_=_ptnr_amidoc_github)
- [Jenkins-2.55.1 for SUSE Linux 12 SP2](https://aws.amazon.com/marketplace/pp/B072F75PP1/ref_=_ptnr_amidoc_github)
- [Jenkins-2.46.2 for Ubuntu 16.04](https://aws.amazon.com/marketplace/pp/B072BN77W4/ref_=_ptnr_amidoc_github)

AMIs for specific Jenkins and OS versions can be created upon request. Please contact contact@kurianinc.us with your requirements.

# Configuration

- After the node is up and running fully, access Jenkins UI using url: http://NODE-IP:8080.
- SSH into the EC2 node and obtain password for the admin user from /var/lib/jenkins/secrets/initialAdminPassword
    - sudo cat /var/lib/jenkins/secrets/initialAdminPassword
- Login as user ‘admin’. Change admin password soon after you login.
- Rest of the configuration steps are application specific and refer product documentation for details.

# Upgrade

An existing Jenkins instance can be migrated to a Jenkins instance spun up from latest version of AMI. Usually that is performed by syncing the JENKINS_HOME directory from old instance to the new instance. However, a specific case of migration can be different and please consult the Jenkins documentation for that.

For help, contact us by email with details of your migration scenario.

# Maintenance and Troubleshooting

Kurian can help with configuring Jenkins for your specific needs. Contact us with details to contact@kurianinc.us

# Remote Access to EC2 Node

Jenkins runs on port 8080 and that must be opened to the network from where you plan to access the application.

The EC2 node can be accessed using any SSL based remote access clients on port 22, using the ssh key you have selected when the node is spun up.

Following are the predefined users available when a node is provisioned:

- Amazon Linux: ec2-user
- Red Hat Linux: ec2-user
- SuSE Linux: ec2-user
- Fedora: fedora
- CentOS: centos
- Debian Linux: admin
- Ubuntu: ubuntu

