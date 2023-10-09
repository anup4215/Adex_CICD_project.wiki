## Prerequisite:
 Make sure you have Jenkins and SonarQube servers up and running. Jenkins typically runs on port 8080, and SonarQube on port 9000. We can refer this [link](https://github.com/anup4215/Adex_CICD_project/blob/main/tools_installation_guide.md) to install on ubuntu.
## Initial Setup:
1. 	In Jenkins, install the required plugins: Docker, SonarQube, and Sonar Quality Gate Plugin. You can do this by navigating to "Manage Jenkins" > "Manage Plugins" > "Available" tab and searching for these plugins.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/2c83f002-721c-439c-959a-1741c8ad4ee7)

 
2.	After installing the SonarQube plugin, go to the plugin's configuration settings in Jenkins by navigating to "Manage Jenkins" > "Configure System." In this section, provide the following information:
•	Name: Give a meaningful name for reference in your Jenkins pipeline.
•	Server URL: Enter the URL of your SonarQube server.
•	Server Authentication Token: To get this token, follow these steps:
In SonarQube, go to "Administration" > "Security" > "Users."
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/0b93a2a6-cb25-4dfc-9ed7-a8a1b9d15b4d)


Click on the "Tokens" button, then "Generate" to create a new token with a meaningful name.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/b125bcaa-bea7-444b-bf4d-1d7d19da19a5)
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/6040c4a6-4579-49de-85af-776c2bfb455a)



Copy the generated token.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/57151f94-dcc4-4e8f-a2fd-1e93cd85aa3f)

  
Back in Jenkins, navigate to "Manage Jenkins" > "Manage Credentials."
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/0352d52c-ba26-48ad-992f-8b6f45c4c7bf)


Add a new credential of kind "Secret Text" and paste the token in the "Secret" field.
3.	Create a webhook to enable communication between Jenkins and SonarQube:
•	In SonarQube, navigate to "Administration" > "Configuration" > "Webhooks."
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/f056d750-3893-4d9c-810d-0425ce3b19e9)

 
•	Provide a name for the webhook and the URL of your Jenkins server suffixed with "/sonarqube-webhook/".
``` 
timeout(time: 1, unit: 'HOURS') {
                      def qg = waitForQualityGate()
                      if (qg.status != 'OK') {
                           error "Pipeline aborted due to quality gate failure: ${qg.status}"
                      }
                    }
```

4.	In your Jenkinsfile (pipeline script), include a stage to verify your code against SonarQube's quality gate. If your code meets the quality gate criteria, the build will proceed; otherwise, it will stop at that stage.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/cc0e9313-7abf-4814-89a2-819e786f18ae)

 
5.	Configure the SonarQube quality gates as needed. You can customize these gates based on your project's requirements.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/250edfb7-b99d-48a1-9936-4d77e285b16f)

 
6.	If the quality gate criteria are met, you will see a "Passed" status in the Jenkins build page.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/3badf01b-f11e-451a-8490-9b9ff8025eb0)

 
In summary, these steps help you integrate SonarQube into your Jenkins pipeline to automatically analyze code quality and enforce quality gate checks. This ensures that only code meeting your quality standards proceeds through the pipeline.
