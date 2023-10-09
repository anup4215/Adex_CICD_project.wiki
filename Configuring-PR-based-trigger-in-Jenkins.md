## Prerequisites: 
Ensure you have a running Jenkins server and a GitHub repository.
Setup:
1.	Install the required Jenkins plugins mentioned in the table below:
* GitHub Pull Request Builder (Version 1.42.1)
* Git (Version 4.2.2)
* GitHub Plugin (Version 1.30.0)
* GitHub API (Version 1.114.1)
### GitHub Pull Request Builder Plugin:
•	This plugin is essential for handling pull requests and triggering Jenkins builds based on them.
•	It exposes a webhook URL (e.g., `<yourJenkins>/ghprbhook/`) that GitHub will use to send metadata.
•	Configure this plugin to:
o	Add comments to your PRs requesting reviews.
o	Add a merge check to your branch protection settings.
o	Start Jenkins builds and report results to GitHub using its API.
### Adding Credentials for GitHub Authentication:
•	You need credentials in Jenkins for two purposes:
1.1 Pulling your source code from GitHub.
1.2 Using the GitHub API to comment on PRs and push merge check results.
•	To add credentials, go to "Credentials" in the main Jenkins menu and choose a scope (e.g., global).
•	Click "Add Credentials" and choose "Username with password" as the kind. Fill in the required information and save the credentials.
•	You can also use an API token instead of a password for authentication if preferred.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/ad91b54d-698f-42ba-8895-93939526c49d)

 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/e1ddb6ff-0111-4090-9edf-c415504591e2)
 
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/0c6fd9ce-4bec-4645-8a44-6f5867d54831)
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/18ed7af2-cdde-4afc-be1b-b01885922787)

 
### Setting the GitHub Project URL:
•	Enter your GitHub project URL. This URL is crucial for routing and determining which project to build when the webhook receives a message. Leaving this field blank will prevent any builds from running.
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/bc8f5189-4c20-4087-8523-af23fc3f8d1a)

### Adding the Repository:
•	To enable Jenkins to build your project, you must add the Git coordinates. Copy the HTTPS clone link from your GitHub project and select the credentials you created earlier.
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/7b578d57-2db5-432e-b5bb-0ce2f6b51a37)

### Configuring the Branch Specifier and Refspec:
•	Configure the refspec as: 
+refs/pull/${ghprbPullId}/*:refs/remotes/origin/pr/${ghprbPullId}/*
•	Set the Branch Specifier (blank for 'any') to: ${ghprbActualCommit}
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/ff5eee65-1753-4f6c-90a5-34815f10fe54)
 
### Enabling GitHub Pull Request Builder:
•	Activate the "GitHub Pull Request Builder" within your Jenkins job.
•	Enable the "Use github hooks for build triggering" option.
•	For security reasons, you can restrict who can trigger builds. Avoid allowing everyone to prevent misuse or spam.
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/056a67dc-47a0-46f9-8459-4ef77a63213a)

### Setting Up Trigger Context:
•	Provide context for your builds by adding a string that will be displayed in merge check messages.
•	Add triggers for "Update commit status during build" and "Build Status Messages" to keep your GitHub checks informative.
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/03467875-d3c8-456d-a9f1-53cfceca00ef)
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/afccbda2-477e-4a8e-8dbb-12ff1b14675d)

 
### Configuring GitHub Repository:
•	In your GitHub repository, navigate to "Settings" and choose "Webhooks."
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/204d814d-0776-453d-8292-a3ce2e24801a)

•	Add a new webhook with your full Jenkins instance URL, including the webhook path (http://Jenkins_machine_url:8080/ghprbhook/) and select "application/json."
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/ed24bf46-7174-4603-9305-48c5c818000f)

•	Under "Which events would you like to trigger this webhook?", select "Commit comments" and "Pull requests."
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/e0f00cc7-ccf6-4af3-8fcb-330724dc9750)

### Create a Test Pull Request:
•	Make a commit to your project on any feature branch and create a Pull Request for testing purposes. Jenkins should start the job you created. Verify that it runs successfully.
Adding the PR Check:
•	To have checks on your pull requests, go to your repository's "Settings" and choose "Branches."
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/606016ae-4b72-4b60-8fef-3a15d18ceb94)

•	Create a new protection rule targeting your base branch (e.g., main or master).
•	Enable "Require status checks to pass before merging" and select your "Jenkins" context.
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/82ae0ddc-e769-4865-8c84-ae175d2052ad)

After completing these steps, your Pull Requests should have checks enabled, ensuring that builds and tests run before merging changes into your main branch.
 
![image](https://github.com/anup4215/Adex_CICD_project/assets/17266488/368dc0f5-fa55-4699-a477-449b1a866d4a)

