# Database Setup

Before proceeding with the Microservice deployment it is a must to have the Database setup done. We have attached [Repo Link](https://github.com/opstree/OT-Microservices) for your reference.

## Let's Begin

In this section of the lab, we'll onboard the teamname-database Service under your team-application.

Prerequisites

  * Your-Team-Application

  * Setup Environments

Follow the steps below for onboarding the database.

Step 1: Fork the [Repository](https://github.com/opstree/OT-Microservices) in your github account.

<img width="1621" height="743" alt="image" src="https://github.com/user-attachments/assets/d01e08d1-e94f-4ad0-a9b6-494d230938cd" />

Step 2: Now integrate [Repository](https://github.com/opstree/OT-Microservices) with the buildpiper and click on Add Repo.

<img width="1592" height="720" alt="image" src="https://github.com/user-attachments/assets/3a364917-c1f3-4990-9d88-d3c592c73246" />

Step 3: Select the Github.

<img width="1575" height="717" alt="image" src="https://github.com/user-attachments/assets/f40d6de3-2c08-4e7e-a413-44899210dd4e" />

Step 4: Enter the following details and you can keep the blank Secrets as it is a public repo.

* Follow this naming convention <yourteamname-microservicename>

<img width="1920" height="867" alt="image" src="https://github.com/user-attachments/assets/17fcd491-2c93-4645-bdaa-17b280a064c5" />

Step 5: Click on Service Overview in your <teamname>-application and Click on Add Service.

<img width="1569" height="746" alt="image" src="https://github.com/user-attachments/assets/51f2b212-2084-4355-9b3a-c99e3bee010a" />

Step 6: Enter your service name and then click on Save & Continue.

* Follow this naming convention <yourteamname-database>

<img width="1920" height="881" alt="image" src="https://github.com/user-attachments/assets/ce1e970c-e148-4222-a117-1962700de498" />

Step 7: Select the following details below.

* Environment: dev

* User Access Role Groups: DEV and DEVOPS

* Select Job Template Version 2: Basic-CI

<img width="1912" height="927" alt="image" src="https://github.com/user-attachments/assets/62f9a247-8f4a-40af-bbad-fdf8bd8fcab1" />

Step 8: Click on Save and Continue.

## Build

* Now, click on Configure Build.

<img width="1908" height="901" alt="image" src="https://github.com/user-attachments/assets/9b7cce39-3017-4919-be0c-a2734b395277" />

* Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

* Select the following details below:

  * Select Branch: Master

  * Build Context: type elasticsearch

  * Enter Docker File Path: Dockerfile and then click on Continue.

<img width="1899" height="915" alt="image" src="https://github.com/user-attachments/assets/36d38c36-9bed-4a19-b6b9-79983291be16" />

* Select the Language: Other and then click on Continue.

<img width="1909" height="893" alt="image" src="https://github.com/user-attachments/assets/96972d16-3ea7-4404-969d-30ff4cca5652" />

* Skip and click on Continue.

<img width="1911" height="894" alt="image" src="https://github.com/user-attachments/assets/f78e8e6e-184a-4bb7-a8c6-a4b150210ef2" />

* Click on Submit.

<img width="1906" height="905" alt="image" src="https://github.com/user-attachments/assets/6f7e48b4-4f9e-48fd-8bae-ad6d49817a53" />

* Click on Build Button and then Trigger Build.

<img width="1634" height="758" alt="image" src="https://github.com/user-attachments/assets/3c72e6fb-0041-4eb6-b7a8-5296a65ae8d0" />

* Scroll down and click on Build#{BuildNumber}, if you want to see the status and logs of the Build Image.

<img width="1527" height="714" alt="image" src="https://github.com/user-attachments/assets/fbdb44ac-4a76-48a1-88a3-94621be4a265" />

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

