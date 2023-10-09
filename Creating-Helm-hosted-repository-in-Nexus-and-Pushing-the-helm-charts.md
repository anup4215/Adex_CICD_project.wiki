## Prerequisites:
 Ensure that you have Jenkins and Nexus servers up and running. By default, Jenkins runs on port 8080, and Nexus on port 8081. You can refer to an installation guide for Ubuntu.
## Initial Setup:
1.	In Nexus, start by clicking on the gear icon, then navigate to "Repositories," and select "Create Repository" to set up a new repository.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/7596c21a-b3fa-4db5-8506-77c131f238e4)

 
2.	When prompted for the repository type, choose "Helm (hosted)" from the available options.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/63face41-d0d1-4f0b-81e4-c109e8c8d325)

 
3.	Provide a meaningful name for the Helm repository and click on "Create Repository" to complete the setup.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/8114bc5d-6469-46a7-8033-bd3672953da9)

 
4.	No further configuration is needed on the Jenkins host because we'll interact with the Nexus repository via its API to publish Helm charts.
5.	To push a Helm chart to the Nexus repository, you can use the following command as an example. Replace the placeholders with your actual values:
```
curl -u admin:$nexus_password http://nexus_machine_ip:8081/repository/helm-hosted/ --upload-file myapp-${helmversion}.tgz -v 
```
In summary, these steps guide you through creating a Helm hosted repository in Nexus and demonstrate how to push Helm charts to it using a simple curl command. This enables you to store and manage Helm charts in Nexus as part of your application deployment process.
