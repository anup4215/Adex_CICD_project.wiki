## Prerequisites:
 Ensure that you have a running Jenkins server and a Gmail account. Additionally, make sure that "insecure apps" access is enabled for your Gmail account.
## Initial Setup:
1.	Install the "Email Extension Plugin" in Jenkins.
2.	Once the plugin is installed in Jenkins, go to "Manage Jenkins" and click on "Configure System." In the "E-mail Notification" section, configure the following details as shown in the provided image.
This is for verifying the mail configuration.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/d8613e27-e705-459c-92cc-82cc6b134784)

 
3.	Under the "Extended E-mail Notification" section in the same configuration page, configure the details as shown in the provided images.
 
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/9d79867d-9920-4372-a8c4-bb460a442f76)
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/165bedd1-4377-4630-b617-45ca311972e6)
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/6b345e5f-fe17-482a-8fe6-1023b9b6eeb1)



 
4.	To send customized emails, you can use the following code as part of your Jenkins pipeline script:
```
post {
		always {
			mail bcc: '', body: "<br>Project: ${env.JOB_NAME} <br>Build Number: ${env.BUILD_NUMBER} <br> URL de build: ${env.BUILD_URL}", cc: '', charset: 'UTF-8', from: '', mimeType: 'text/html', replyTo: '', subject: "${currentBuild.result} CI: Project name -> ${env.JOB_NAME}", to: "anup.mhrzan7@gmail.com";  
		}
	}
```
5.	Make sure that the Gmail account used for authentication in Jenkins has "Less secure apps access" enabled. You can check and enable this setting in your Gmail account settings.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/b9d9327f-fd9a-48ce-8b86-eab5bcab134f)

 
6.	In some cases, you may need to perform additional settings for Gmail, such as allowing access from outside sources. This can be done by following the instructions at https://g.co/allowaccess. This step may be necessary to resolve certain issues.
7.	You can customize the default email subject using variables such as `$PROJECT_NAME`, `$BUILD_NUMBER`, and `$BUILD_STATUS`. For example:
•	Default Subject: `$PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS!`
•	Default Subject (Alternative):`$PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS:`
8.	To view the results of email notifications, check the console output at the provided `$BUILD_URL`.
In summary, these steps guide you through configuring a Gmail-based mail server in Jenkins, allowing you to send customized email notifications as part of your Jenkins pipelines. Make sure to enable the necessary Gmail settings and perform any additional steps if required for external access.
