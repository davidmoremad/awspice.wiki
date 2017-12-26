## About AwsManager

AWSManager is a wrapper tool of Boto3 library to list inventory of your AWS infrastructure

The objective of the wrapper is to abstract the use of AWS, being able to dig through all the data of our account. This tool allows us for example:

* **Locate elements** - Search for a specific instance in all accounts and regions.
* **Filter elements** - Filter important services exposed to internet (ssh, rdp).
* **Reduce expenses** - Save costs by finding unused IPs, unattached volumes or ELB without instances.
* **Check site status** - Get the balancer that is behind a domain, its instances and all its attributes (system and instance checks).

## What can be used for?

* **Pentesting** ─ In the security scene, AwsManager can be used to check the status of an infrastructure, verifying the integrity of the configurations, the status of the certificates, the rotation of logs, the encryption of buckets...

* **DevOps** ─ AwsManager could serve as help in the deployment pipeline of environments, to take instances of a balancer, provision them and re-include them. It also allows you to obtain a list of assets and elements in different accounts and regions, allowing you to obtain a complete inventory quickly and easily.


### Table of contents

- **[[1. Installation]]**
- **[[2. Authorization]]**
- **[[3. ServiceManager]]**
- **[[4. Generic functions]]**
- **[[9. Troubleshooting]]**