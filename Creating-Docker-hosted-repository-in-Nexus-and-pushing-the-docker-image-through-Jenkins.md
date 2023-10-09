## Prerequisites:
 Ensure that you have Jenkins and Nexus servers up and running. By default, Jenkins runs on port 8080, and Nexus on port 8081. If you're using Ubuntu, you can refer to a guide for installation. [Link](https://github.com/anup4215/Adex_CICD_project/blob/main/tools_installation_guide.md)
## Initial Setup:
1.	In Nexus, start by clicking on the gear icon, then navigate to "Repositories," and select "Create Repository" to set up a new repository.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/c82d6088-6a20-4086-a182-3d38a4cdf1f4)

 
2.	When prompted for the repository type, choose "Docker (hosted)" from the available options.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/55c623ed-66de-42c0-b214-45d3e7cfa005)

 
3.	Fill in the necessary details for the repository:
•	Name: Provide a unique name for your Docker repository.
•	Enable the checkbox next to "HTTP" and specify a valid port, preferably 8083.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/f0598229-2d8b-4ff4-bd7a-d1992c12b603)

 
•	After configuring these settings, click on "Create Repository" to complete the setup.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/956c99a8-d9b9-46e4-bf75-3be99dac8b25)

 
4.	On your Jenkins host, you need to configure Insecure Registries to allow connections to your Nexus repository. To do this:
•	Edit or create a file at `/etc/docker/daemon.json` on your Jenkins host.
•	Add the following details, specifying the IP address of your Nexus machine and the chosen port (8083):
`{ "insecure-registries": ["nexus_machine_ip:8083"] } `
5.	After making changes, apply them by restarting the Docker service:
`systemctl restart docker `
6.	To verify that the registry has been successfully added, you can check the Docker configuration by running:
docker info 
7.	Finally, from your Jenkins host, you can test the Docker registry connection by executing:
`docker login -u nexus_username -p nexus_pass nexus_ip:8083 `
In summary, these steps guide you through creating a Docker hosted repository in Nexus, configuring Docker to recognize the Nexus registry, and testing the connection from your Jenkins host. This enables you to push Docker images to the Nexus repository as part of your CI/CD pipeline.
