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

<img width="1920" height="881" alt="image" src="https://github.com/user-attachments/assets/3911d588-767a-4189-bc8d-169650d9df27" />

# Deployment

* To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

<img width="1520" height="735" alt="image" src="https://github.com/user-attachments/assets/5a645e61-a072-459b-a228-4360ddc04185" />

* Fill in the Required Details for Deployment section and Access Level and click on Continue.

  * Service Name: your-teamname-application-dev-dev # This name will come automatically

  * Image Name: your-teamname-application/dev/dev # This name will come automatically

  * Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  * Desired Replica Count: 1 # This name will come automatically

<img width="1903" height="875" alt="image" src="https://github.com/user-attachments/assets/1ad5c530-5691-43d3-86b5-ba52d75ef361" />

* Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database

* Name: es-port

* Port: 9200

* Target Port: 9200

* Click on Update and then Continue.

<img width="1920" height="882" alt="image" src="https://github.com/user-attachments/assets/859a9d4d-0be3-4a5a-8689-49ae9f2e9613" />

* Fill in the Required Details for Request Quota and click on Continue.

  * Request Memory Quota: 300

  * Request CPU Quota: 300

  * Limit Memory Quota: 1500

  * Limit CPU Quota: 1500

<img width="1901" height="880" alt="image" src="https://github.com/user-attachments/assets/c750b753-c097-4fcc-ab90-1c4019f6e8f3" />

* Leave all the values as default and then click on Submit.

<img width="1902" height="867" alt="image" src="https://github.com/user-attachments/assets/fec2f759-730f-4ba8-80c4-4d114f8a4a65" />

* Let's deploy the image

* Click on Deploy icon, select tag and Click on Trigger Deploy button.

  * tag: latest

<img width="1585" height="745" alt="image" src="https://github.com/user-attachments/assets/c8fe07c2-72c5-483a-bfed-37a61e4551d5" />

* For checking the running status of your deploy details. Scroll down and click on Deploy#{Build Number}.

<img width="1606" height="746" alt="image" src="https://github.com/user-attachments/assets/aa5d8513-6b3c-4be7-ad73-b99066c69c66" />

* You can see the logs.

<img width="1914" height="828" alt="image" src="https://github.com/user-attachments/assets/ddde0bc8-72c2-47f9-8163-67f5a6c5ed64" />

* You can also visualize your pod deployment by clicking on Monitoring icon.

<img width="1634" height="480" alt="image" src="https://github.com/user-attachments/assets/2d59460c-23e5-4f89-9a04-108cd481fe8f" />

<img width="1910" height="863" alt="image" src="https://github.com/user-attachments/assets/12155d10-579f-46e3-bf28-b90f39146b2b" />

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD.....

