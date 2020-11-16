# Welcome to the learn-devops.io wiki!

### Setting up the Local DevOps environment
* [Linux](https://github.com/blrk/learn-devops.io/blob/master/setup/README.md)
* [Mac](https://github.com/blrk/learn-devops.io/wiki/Mac-Setup#setting-up-docker-on-mac-environment)
* [Windows](https://github.com/blrk/learn-devops.io/wiki/Windows)
### Setting up vagrant
* [Mac](https://github.com/blrk/learn-devops.io/wiki/Vagrant-Mac-Setup)
* [Linux](https://github.com/blrk/learn-devops.io/edit/master/setup/README.md)
### Tweak book-ms configs
* [Vagrant file](https://github.com/blrk/learn-devops.io/blob/master/misc/Vagrant)
* [Shell script file](https://github.com/blrk/learn-devops.io/blob/master/misc/bootbootstrap.sh)
### Setting up the CI/CD pipeline using AWS Cloud
* [Install Jenkins](https://github.com/blrk/learn-devops.io/blob/master/setup/install-jenkins.md)
* [Create my first Jenkins Job](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/my-first-jenkins-job.md)
* [Install git and Maven](https://github.com/blrk/learn-devops.io/blob/master/setup/install-git-maven.md)
* [Create your first Maven Build](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/Create-maven-build.md)
#### Deploy on a VM
* [Install Apache Tomcat Server](https://github.com/blrk/learn-devops.io/blob/master/setup/install-tomcat.md)
* [Deploy a War file in Tomcat](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/Deploy-warfile.md)
* [Track the code and Deploy into a VM](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/Track-code-change-and-deploy.md)
#### Deploy on Docker
* [Install Docker in a VM](https://github.com/blrk/learn-devops.io/blob/master/setup/install-docker.md)
* [Connect Docker VM to Jenkins server](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/connect-jenkins-with-docker.md)
* [Copy deployment files into Docker VM and run a container](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/copy-deployment-files-dockerVM.md)
* [Deploy a container using Jenkins](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/Deploy-container-using-jenkins.md)
#### Deploy using Ansible
* [Setup Ansible host ](https://github.com/blrk/learn-devops.io/blob/master/setup/install-ansible.md)
* [Integrate ansible with Jenkins and Test using a job ](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/integrate-ansible-jenkins.md)
* [Create and run docker image using a playbook](https://github.com/blrk/learn-devops.io/blob/master/ansible/create-tomcat-image-and-run.md)
* [Deploy a container using ansible](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/deploy-using-ansible.md)
* [Delete a running container and run new when code changes using Ansible](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/delete-existing-container-create-ansible.md)
* [Integerate DockerHub with Ansible](https://github.com/blrk/learn-devops.io/blob/master/ansible/docker-hub-integeration.md)
* [Create and push the image to DockerHub using ansible](https://github.com/blrk/learn-devops.io/blob/master/ansible/Create%20push-image-dockerhub.md)
* [Jenkins Job to create a Docker container using Ansible playbook](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/job-create-docker-container-through-ansible.md)
#### Setting up - Kubernetes cluster on AWS 
* To create an automated CI/CD pipeline using k8 cluster, integrate Ansible and Jenkins with k8 cluster. Please follow the subsequent steps to create the setup  
* [Setting up - Kubernetes cluster ](https://github.com/blrk/learn-docker.io/blob/master/setup-k8-management-node.md)
* [Create my first service using yaml files](https://github.com/blrk/learn-devops.io/blob/master/Kubernetes/kits-app.md)
* [Integrate Kubernetes cluster with Ansible](https://github.com/blrk/learn-devops.io/blob/master/Kubernetes/kub-ansible-integrate.md)
* [Create Continuous Deployment Job using Ansible](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/cd-job-ansible.md)
* [Create Continuous Integration Job using Ansible](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/CI-Ansible.md)
* [Integerating Jenkins CI/CD job to deploy in a kub-cluster](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/integerate-CI-CD.md)
* [Automate the deployment on kub-cluster using rollingupdate](https://github.com/blrk/learn-devops.io/blob/master/jenkins-jobs/rolling-update.md)