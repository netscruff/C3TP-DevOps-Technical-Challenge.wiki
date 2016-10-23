# High-level review
For the technical challenge I decided to look at automating the deployment of compute infrastructure in OpenStack and deployment of a general purpose analysis framework for research data in the cloud that could be used in conjunction with a CI/CD pipeline to automate testing. I chose Ansible for the automation and deployment tool and Apache Spark for the distributed processing. I chose to remove the deployment of a CI/CD pipeline tool out of the challenge but will discuss how to integrate the automated deployment into a CI/CD pipeline.

# Detailed exposition
##Choice of tools or methods
I choose to look at OpenStack automation primarily due to my experience with setting up OpenStack and familiarity with the OpenStack API. Ansible was chosen due to familiarity with the tool and modules support in versions greater than 2.0 for OpenStack automation. I did not have previous experience using the OpenStack module in Ansible prior to working on this challenge.
##Choice of language(s)
Apache Spark was chosen due to previous success our developers had with the project and the simplicity of the programming in Spark in contrast to Apache Hadoop. 
##Any assumptions made
Ansible version of 2.0 or greater is required to support the os_server module for creating/deleting instances in OpenStack. Ansible playbooks tested against our development OpenStack installation running the Liberty release of OpenStack which was deployed using Openstack-Ansible. The project I was using for deployment has both a private network and is bridged to our external network. An openrc file from an OpenStack project should be sourced prior to running any of the playbooks so the credentials can be read from the environment in the playbooks. The host I used to run the playbooks is a CentOS 6.8 server with Python 2.7 installed and activated via RedHat Software Collections. Ansible and OpenStack clients are installed via pip in a Python virtual environment. OpenStack cloud images are the cloud version of Ubuntu 14.04. The cloud image need to have Python available in order for Ansible modules to run after the initial launch.
##How various components fit together into a usable system
Due to the time constraints of the challenge, the CI/CD system integration was not tested as part of the development of the Ansible playbooks.

The client system and the command line execution of the playbooks takes the pace of the CI/CD system. In the completed system with the CI/CD system in place, the CI/CD system would have the credentials necessary in a OpenStack project to launch/destroy instances, configure the networking, clone/pull git repositories and notify staff in the case of broken builds. A push to the code repository could trigger the automated deployment, execution and teardown of the infrastructure. Collection of metrics related to instance launches and code execution could be collected to determine both performance of the OpenStack infrastructure, the Spark application or even the underlying Spark version being deployed.

#Discussion of workflow
In order to run the playbooks the host needs git, python 2.7 and python virtualenv installed. Run the following commands to setup the environment to run the playbook. If you are using a system that doesn't have a Python 2.7 environment activated by default, activate it priory to running these commands. For a CentOS 6.8 system with SCL installed `scl enable python27 bash` would work. An openrc file from a OpenStack project should be sourced before running the Ansible playbook so it has the credentials and API endpoints available to interact with the OpenStack API.

    git clone git@github.com:netscruff/C3TP-DevOps-Technical-Challenge.git
    cd C3TP-DevOps-Technical-Challenge/deploy
    ./bootstrap.sh
    source venv/bin/activate
    cd ansible
    ansible-galaxy install -r install_roles.yml
    ansible-playbook site.yml

There are README.md files in each of the subdirectories that explain what each of the files are used for. The Ansible playbook in this repository will perform the following actions:
* Launch three nova compute instances connected to the public network
* Add the three instances to Ansible dynamic inventory
* Install Apache Spark on each instance that has been added to the inventory in the spark group

The https://github.com/netscruff/C3TP-DevOps-Technical-Challenge/blob/master/deploy/ansible/roles/create_instances/vars/main.yml file contains some variables that are specific to our OpenStack deployment, namely the instance id for out Ubuntu Trusty cloud image, the id for our public network and the key pair name for the user I'm running Ansible under. There is one task that remains to be implemented this playbook which is to wait for the remote instance to fully initialize so the Spark installation can be performed. Due to the idempotent nature of the playbook execution and 2nd run of the playbook after waiting for the instances to launch will result in successful deployment. On subsequent runs of the playbook, additional instances will not be launched by the playbook as the instances are referenced by their name and the os_server module checked if the instance exists before attempting to launch a new instance. A revision of the playbook could allow for a step to wait for the ssh server to be initialized on the hosts before continuing execution of the play.

#Other approaches considered
OpenStack now has the Sahara project to provision Hadoop or Spark clusters and can integrate with Mesos. Time constraints on the challenge ruled out using this project but I'll be looking at Sahara with our software developers at Duke as we transition our Spark jobs from running on our HPC cluster to using OpenStack. Sahara uses OpenStack Heat for cloud orchestration and I did get Heat working during this challenge for launching instances but settled on Ansible since the galaxy role automated the installation of Spark.

The number of Spark nodes that gets launched is hard coded in this demo. A more flushed out version of the automation would allow for dynamic numbers of Spark nodes and could be used for determining the optimal size of the cluster to deploy for data processing.

#Further integration to explore
Time constraints make it impractical to implement the CI/CD workflow into the demo but there are a couple of CI tools that I would consider. Jenkins is a popular open source automation server that could be deployed within the OpenStack environment and pull down git repositories containing Spark applications. Jenkins has an Ansible plugin that would allow execution of the playbook and automated instance provisioning. Jarvis is another popular automation tool but since it's externally hosted it may not be trusted with OpenStack credentials for the private cloud. In our case at Duke, our OpenStack installation is on the Medicine network which is firewalled from the Internet and the OpenStack API would not be available outside of the network.