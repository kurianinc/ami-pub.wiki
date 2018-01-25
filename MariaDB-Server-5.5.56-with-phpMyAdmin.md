# MariaDB Server AMI

When an AWS EC2 node is spun up using Kurian’s MariaDB Server AMI, the popular database platform, the open-source version of MySQL, is fully operational with:
- MariaDB database server running, root user secured.
- phpMyAdmin started up on the same host that can be used to administer MariaDB server from a web browser.

All the necessary software – MariaDB, PHP, phpMyAdmin and Apache, have been baked into the AMI - pre-installed and configured for use when an EC2 node is spun up from it.

# Features

- The AMI  has MariaDB server pre-installed and secured.
- phpMyAdmin installed and securely configured to connect to the MariaDB instance on the host.
- After the EC2 node is spun up, you can connect to MariaDB using phpMyAdmin user interface on a web browser to administer the database instance.

# How It Works

- Install MariaDB server and secure it by performing steps such as adding password to the root user.
- Install phpMyAdmin to administer MariaDB.
- Install PHP and dependent libraries that are needed to connect to the database.
- Install Apache and configure it for phpMyAdmin to work.
- Configure MariaDB server and phpMyAdmin start automatically upon reboot.

Though the steps above are not very hard to do, it requires some technical skills to get everything right for the apps to start up and run securely.

The MariaDB Server AMI comes with all the above steps baked in, so the EC2 node spun up from it will be usable from the get-go.

# Supported Platforms

Pick any one of the Linux platforms listed below to run your Wordpress instance. The links will take you to AWS Marketplace where you can subscribe the related AMI to spin up the EC2 instance.

(Below section, TBD)
- [MariaDB Server 5.5.56 for Amazon Linux] (https://aws.amazon.com/marketplace/pp/B01DSZJCZW)
- [MariaDB Server 5.5.56 for SuSE Linux Enterprise Server 12 SP3]
 (https://aws.amazon.com/marketplace/pp/B01DSZJCZW)
- [MariaDB Server 5.5.56 for Fedora Linux 23](https://aws.amazon.com/marketplace/pp/B01DSZAJHM)
- [MariaDB Server 5.5.56 for RedHat Linux 7.4](https://aws.amazon.com/marketplace/pp/B01DSZAECC)
- [MariaDB Server 5.5.56 for Debian Linux 8 (jessie)](https://aws.amazon.com/marketplace/pp/B01DSZ2542)
- [MariaDB Server 5.5.56 for CentOS 7.4](https://aws.amazon.com/marketplace/pp/B01DSYI6BY)
- [MariaDB Server 5.5.56 for Ubuntu 16.04](https://aws.amazon.com/marketplace/pp/B01CYGU5LQ)

If Wordpress AMI is not listed here for your favorite platform, Kurian might be able to create that for you on demand. Contact us!

# Configuration

- After the EC2 node is up and running, access phpMyAdmin app using url: http://NODE-IP/mariadbadmin/. 
- Login as user ‘admin’. The password is the instance id of the newly spun up EC2 node. Obtain that from the AWS EC2 console.
- You can start configuring MariaDB instance and creating database objects using the phpMyAdmin app.


# Host Access

You can login to the EC2 node using an SSH client. The exact steps will depend on the Linux distribution and the network configuration of the environment where EC2 node runs.

# Database Access

- The access for standard "root" user has been secured by adding a password which would be the instance id of the node.
- To secure the environment, root is prevented from accessing the database using phpMyAdmin. Instead, use the user "admin" with EC2 instance id as the password.

# Accessing Database Over Internet

The access to database using phpMyAdmin is over HTTP. Such an access is OK when done within a secured network such as within a company's Corp network in which case, direct access to AWS could be provisioned via a VPN.

It is not recommended to access databases with sensitive data over Internet (a use case would be accessing MariaDB server running in AWS from a computer in a small business office). In such a scenario, secure phpMyAdmin by accessing it over HTTPS.

# Maintenance and Troubleshooting

- Look at the Apache error logs under /var/log/apache2/ or /var/log/httpd, depending on the Linux platform.
- For phpMyAdmin configurations, look at /etc/phpMyAdmin/config.inc.php.
- For Apache configuration for phpMyAdmin look at /etc/httpd/conf.d/phpMyAdmin.conf on RedHat distributions or corresponding file on Debian platforms.

# Customization

We do following customizations upon request:
- MariaDB or phpMyAdmin configurations changes to suit your requirements.
- Release AMIs for unsupported versions of MariaDB, PHP, phpMyAdmin and Apache, and, Linux distributions. 

Send us an email with the details to contact@kurianinc.us. 

# Remote Access to EC2 Node

The EC2 node can be accessed using any SSL based remote access clients on port 22, using the ssh key you have selected when the node is spun up.

Following are the predefined users available when a node is provisioned:

* Amazon Linux: ec2-user
* Red Hat Linux: ec2-user
* SuSE Linux: ec2-user
* Fedora: fedora
* CentOS: centos
* Debian Linux: admin
* Ubuntu: ubuntu
