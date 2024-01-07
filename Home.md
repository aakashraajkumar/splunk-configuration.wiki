## USAGE OF SPLUNK

* Log Management.
* Security Information and Event Management.
* IT Operations and Monitoring.
* Analyze data through patterns in a Analytical Manner

## SIEM Tool Architecture:
* Forwarders: Collect data from many sources and transmit it to Splunk 
* Indexers: Store and index data for easy searching and monitoring.
* Search Head: A user interface for searching, visualizing, and analyzing data
* Splunk Apps and Add-ons: A plugin for a specific job can be introduced.
* Server for Deployment: Configurations and upgrades are managed across various Splunk instances.

## Advantages:
* Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.
* Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.
* Can add multiple Plug-ins so we can create our own customized dashboards
* Search Capabilities - Powerful search language (SPL) for complex queries and analytics.
* Large community support and numerous pre-built apps and integrations.

## Disadvantages:
* Licensing costs can be significant for large-scale deployments.
* Setting up and maintaining Splunk in a distributed environment can be complex.
* Requires significant hardware resources, especially for large deployments.
* There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.

## Features:
* Search Processing Language (SPL): Allows complex querying and analysis.
* Customized Dashboards: Enables creation of customizable visualizations and dashboards.
* Machine Learning Toolkit: Allows predictive analytics and anomaly detection.
* Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).
* Security and Compliance: Provides features for securing data and meeting compliance requirements.

### Steps to install and configure splunk.
1.Start Installing Universal Forwarder in the system where you usually attack in my case i have done in kali linux.

![splunk kali](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/18f9d22e-a969-40ff-9e69-4b27763c1a81)

2.Now start with accepting license and set up username and Password
![splunk kali2](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/5a7329aa-a93e-4b16-a26a-4b567de2ae8c)

![splunk kali 3](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/71dd5605-62dd-48ed-8611-0ef855d3e0d2)

3.Now Configure with 2 parameters

![splunk kali4](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/4aea0b75-cf18-4c77-908e-f55749d79ef8)

4.We have to write a command what to monitor and restart

![splunk kali5](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/505f23db-7c81-4139-9078-6c7bb9587722)

5.First of all install Splunk Enterprise on your host OS can be windows, kali Linux , Mac After Installing setup with Username and Password in Splunk Enterprise.

![splunk windows](https://github.com/aakashraajkumar/splunk-configuration/assets/73184652/8c5413af-e61a-4151-9992-70e5bb8e800a)

