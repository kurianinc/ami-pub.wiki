# Jenkins Build Slave

In a Jenkins based CI/CD pipeline the Jenkins slaves are the work horses. A slave machine is configured to perform variety of tasks - compilation of application source code, executing playbooks and running a wide range of automation tasks. 

The Kurian Jenkins slave AMI is preloaded with most of the popular tools that are required to run such automations tasks:
 * Git Client
 * Ant
 * Maven
 * Gradle
 * Java OpenJDK 8 as the default Java version 
 * OpenJDK releases from 9 through 14. 
 * C/C++ compilers
 * Go compiler
 * Python 2.7 and 3.x
 * Node.js
 * Ansible
 * AWS CLI
 * kubectl
 
All the tools are installed following official guidelines so you don't need to deal with any custom environment and you can build on the baseline build platform available on this AMI.

The build slaves spun up from this AMI work the best with Jenkins server created from Kurian's AMI for [[Jenkins Server|Jenkins-2.x-AMI-by-Kurian]]. AMIs are available for all the major Linux distributions. 

# Features
All the compilers, interpreters and other tools that are normally used by build and automation jobs are installed on the AMI.

## OpenJDK releases

- OpenJDK is the default version of Java available on the AMI.
- The OpenJDK versions 9 and above are installed under `/opt/java`. For example, release 9 is available under `/opt/java/jdk-9`. For the actual path and related info check under `/opt/java` and point JAVA_HOME to appropriate path as needed.

## C/C++
`gcc` and `g++` are available on the AMI and the related standard header files.

## Go
Latest version of Go is installed and available in the system path. Run `go version` to see the version info.

## Python
The default version of Python available on the AMI is Python 3. Python 2.7 is also available on the AMI and it may have to be accessed as `python2` or `python2.7`. 

Please note the Python paths are slightly different on each Linux distribution as we didn't make any attempt to standardize to avoid customization. 

# Node.js
Latest version of Node.js executable is available in the system path.

## Git client
Git client is installed and available in the system PATH as `git`.

## Ant
The system environment variable `ANT_HOME` points to the install location of Apache Ant.

## Maven
Latest version of Maven is installed and it can be accessed as `mvn` from the system path.

## Gradle and Yarn
Latest stable releases of `Gradle` and `Yarn` are installed. The system environment variable `GRADLE_HOME` points to the install location.

## Ansible
A recent version of Ansible is available on the AMI. To the see the installed version and the Python interpreter it uses, run `ansible --version`.

## AWS CLI
The AWS CLI command `aws` can be accessed as `aws` or `/usr/local/bin/aws` depending on the Linux distribution.

## kubectl
A recent version of the `kubectl` command-line tool is installed for Jenkins jobs that need to access Kubernetes clusters.

# How It Works
In a Jenkins based CI/CD pipeline, the Jenkins jobs can be configured to run on a slave host, and that is the best practice. On the Jenkins server side the build slaves are called nodes. A node can be configured to work with Jenkins server different ways and for the details look at the section on configuration.

# Supported Platforms

Click on the links below to take you to Amazon Marketplace for spinning up EC2 nodes.

- [Jenkins Build Slave AMI for Debian 10](https://aws.amazon.com/marketplace/pp/B071FPC4TW/ref=_ptnr_amidoc_github) 

# Unsupported Platforms & Configurations
Kurian releases latest, stable versions of open source software on popular Linux distributions. If you need a configuration that is not currently available in marketplace, send us your requirements to contact@kurianinc.us. Please include the following info in the email:
- Name of Software to be on the AMI with version numbers.
- Linux distribution and the version.
- The EC2 instance type you plan to use (optional).


# Configuration

After spinning up the EC2 node using this AMI use one of the following methods to configure it as a build node on the Jenkins server. The Jenkins servers built from Kurian AMIs are the best suited for building CI/CD infrastructure.

## Automatically provisioned build nodes using Amazon EC2 plugin

## Build node as an SSH client

## Build node as a JNLP web client

# Upgrade
As a best practice, in-place update of a Jenkins slave node is discouraged. The `agent.jar` file is downloaded from or pushed by (depending on the configuration method used) Jenkins server, and make sure the `agent.jar` runs on the slave node is compatible.

# Maintenance and Troubleshooting

Kurian can help with configuring Jenkins for your specific needs. Contact us with details to contact@kurianinc.us

# Remote Access to EC2 Node
The communication between Jenkins master and slave host is over ssl and port 22 must be opened on the slave host for the Jenkins master. 

The headless user is needed on the slave host for the communication between Jenkins master and slave. On the AMI `jenkins` has been setup for that purpose.

In addition, following are the standard AWS defined users available when a node is provisioned:
- Amazon Linux: ec2-user
- Red Hat Linux: ec2-user
- SuSE Linux: ec2-user
- Fedora: fedora
- CentOS: centos
- Debian Linux: admin
- Ubuntu: ubuntu

