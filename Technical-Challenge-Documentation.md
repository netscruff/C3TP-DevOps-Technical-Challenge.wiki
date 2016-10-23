# High-level review
For the technical challenge I decided to look at automating the deployment of compute infrastructure in OpenStack and deployment of a general purpose analysis framework for research data in the cloud that could be used in conjunction with a CI/CD pipeline to automate testing. I chose Ansible for the automation and deployment tool and Apache Spark for the distributed processing. I chose to remove the deployment of a CI/CD pipeline tool out of the challenge but will discuss how to integrate the automated deployment into a CI/CD pipeline.

# Detailed exposition
##Choice of tools or methods
I choose to look at OpenStack automation primarily due to my experience with setting up OpenStack and familiarity with the OpenStack API. Ansible was chosen due to familiarity with the tool and modules 
##Choice of language(s)
Apache Spark was chosen due to previous success our developers had with the project and the simplicity of 
##Any assumptions made
Ansible version of 2.0 or greater is required to support the os_server module for creating/deleting instances in OpenStack. Ansible playbooks tested against our development OpenStack installation running the Liberty release of OpenStack which was deployed using Openstack-Ansible. The project I was using for deployment has both a private network and is bridged to our external network.
##How various components fit together into a usable system
