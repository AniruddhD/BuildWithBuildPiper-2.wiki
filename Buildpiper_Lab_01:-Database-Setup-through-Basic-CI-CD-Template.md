# Database Setup

Before proceeding with the Microservice deployment it is a must to have the Database setup done. We have attached [Repo Link](https://github.com/opstree/OT-Microservices) for your reference.

## Let's Begin

In this section of the lab, we'll onboard the teamname-database Service under your team-application.

Prerequisites

  * Your-Team-Application

  * Setup Environments

Follow the steps below for onboarding the database.

Step 1: Fork the [Repository](https://github.com/opstree/OT-Microservices) in your github account.


<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/c6670552-4794-46f0-9b7e-eae24557af02" />


Step 2: Now integrate [Repository](https://github.com/opstree/OT-Microservices) with the buildpiper and click on Add Repo.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/d6b4f16d-bced-4716-860a-4dfd54b9c2c3" />


Step 3: Select the Github.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/482f7bfb-33e8-4dc5-9eff-56d9fc37149e" />

Step 4: Enter the following details and you can keep the blank Secrets as it is a public repo.

* Follow this naming convention <yourteamname-microservicename>

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/17fcd491-2c93-4645-bdaa-17b280a064c5" />

Step 5: Click on Service Overview in your <teamname>-application and Click on Add Service.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/b0821e2c-44fd-410a-9761-f9e10c1fa676" />


Step 6: Enter your service name and then click on Save & Continue.

* Follow this naming convention <yourteamname-database>

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/1a343c8e-ae8d-47af-9719-4684ad0bef38" />


Step 7: Select the following details below.

* Environment: dev

* Select Job Template Version 2: Basic-CI

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/a2b2f892-f452-4bec-a530-e097cb78497b" />

Step 8: Click on Save and Continue.

## Build

* Now, click on Configure Build.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/0064a7dc-90da-4833-80ff-e9ec679e582d" />

* Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

* Select the following details below:

  * Select Branch: Master

  * Build Context: type elasticsearch

  * Enter Docker File Path: Dockerfile and then click on Continue.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/9c4b8054-9766-4d52-bf49-8a4f023e209e" />

* Select the Language: Other and then click on Continue.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/ca03a5ec-673d-4ce4-95c4-6c2687ceeacc" />

* Skip and click on Continue.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/23ab52d8-c144-46df-878d-dabd7f796ecf" />


* Click on Build Button and then Trigger Build.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/a6f72d3a-a4e0-4ca5-a1b9-bec8c0b398f0" />


* Scroll down and click on Build#{BuildNumber}, if you want to see the status and logs of the Build Image.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/d2f62032-e8f2-4316-9022-c8cc9d64df10" />

* As we can see that our Build Job completed successfully.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/9ee8ed48-36bf-46da-9f78-0c8446a61068" />

# Deployment

* To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/64257cd4-9280-4790-8b31-d3316aa3893f" />

* Fill in the Required Details for Deployment section and Access Level and click on Continue.

  * Service Name: your-teamname-application-dev-dev # This name will come automatically

  * Image Name: your-teamname-application/dev/dev # This name will come automatically

  * Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  * Desired Replica Count: 1 # This name will come automatically

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/90c2004e-d6ed-4f33-8866-f1df85ac16c9" />

* Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database

* Name: es-port

* Port: 9200

* Target Port: 9200

* Click on Update and then Continue.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/549906a7-da29-4e52-9402-ef459319cc59" />

* Fill in the Required Details for Request Quota and click on Continue.

  * Request Memory Quota: 300

  * Request CPU Quota: 300

  * Limit Memory Quota: 1500

  * Limit CPU Quota: 1500

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/37ccb9b3-796a-4f73-8fec-82ea910ec19c" />

* Leave all the values as default and then click on Submit.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/d058b878-b77f-4172-92d2-c47642e79071" />

* Let's deploy the image

* Click on Deploy icon, select tag and Click on Trigger Deploy button.

  * tag: latest

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/c377342f-9eb8-48c2-b736-472896c459ba" />


<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/c655bbcb-6e4d-42f9-80f0-28875afb7bcb" />


* For checking the running status of your deploy details. Scroll down and click on Deploy#{Build Number}.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/7fada0af-2de2-4ca2-be86-bfba4a3f0a78" />

* You can see the logs.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/36c375b3-fa24-4534-a5cb-e6badc5011d4" />

* You can also visualize your pod deployment by clicking on Monitoring icon.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/9aca1002-6afd-4276-baf9-921f55f74d59" />


<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/2bf6b0b5-0978-4edd-8c5d-8a37ce3f1fd7" />

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD.....

