# Application Setup

As we have already set up the Database.

## Let's Begin

In this section of the lab, we'll onboard the teamname-microservice Service under your team-application.

Prerequisites

  * Team-Application

  * Setup Repo Integration

  * Setup Environments

  * Setup Database

Follow the steps below for onboarding the application.

Step 1: Click on Service Overview in your <teamname>-application and Click on Add Service.

<img width="1569" height="746" alt="image" src="https://github.com/user-attachments/assets/d58c2b54-6a14-497d-ad34-ed67cabb6879" />

Step 2: Enter your service name and then click on Save & Continue.

* Follow this naming convention <yourteamname-microservicename>

<img width="1920" height="804" alt="image" src="https://github.com/user-attachments/assets/bb7cede7-40f0-4b6d-84f8-3e56d14fca95" />

Step 3: Select the following details below.

* Environment: dev

* User Access Role Groups: DEV and DEVOPS

* Select Job Template Version 2: Basic-CI

<img width="1912" height="927" alt="image" src="https://github.com/user-attachments/assets/95bb7680-84e0-48ad-93f0-4bb72a443585" />

Step 4: Click on Save and Continue.

## Build

* Now, click on Configure Build.

<img width="1897" height="928" alt="image" src="https://github.com/user-attachments/assets/84c0a4a0-2c48-4cc4-b9c9-7cc1ec494cde" />

* Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

* Select the following details below:

  * Select Branch: Master

  * Build Context: type employee/

  * Enter Docker File Path: Dockerfile and then click on Continue.

<img width="1909" height="869" alt="image" src="https://github.com/user-attachments/assets/3d8b4d7f-60c3-4b46-a85f-2d17d739db7f" />

* Select the Language: Golang and then click on Continue.

<img width="1906" height="928" alt="image" src="https://github.com/user-attachments/assets/d4bd16f5-5412-4a81-bd50-3044665ff290" />

* Skip and click on Continue.

<img width="1899" height="853" alt="image" src="https://github.com/user-attachments/assets/5d6a3520-4781-4a08-ace1-d3a03cbdfd58" />

* Click on Submit.

<img width="1903" height="836" alt="image" src="https://github.com/user-attachments/assets/cc6e1c71-35fb-412c-bab9-ebde11375b08" />

* Click on Build Button and then Trigger Build.

<img width="1367" height="628" alt="image" src="https://github.com/user-attachments/assets/773706a2-bde8-43c7-8add-a3217bdb4f4c" />

* Scroll down and click on Build#{BuildNumber}, if you want to see the status and logs of the Build Image.

<img width="1489" height="713" alt="image" src="https://github.com/user-attachments/assets/a9508724-4d4e-442f-b87d-c09b9bf7b417" />

* As we can see that our Build Job completed successfully.

<img width="1920" height="810" alt="image" src="https://github.com/user-attachments/assets/2d6d12d0-5fab-4b1d-8a54-14f9921b85c0" />

## Deployment

### Note
Before proceeding ahead with the deployment. We need to need to update a config.yaml

* Let's say first we are creating it for dev environment. We need to click on your teamname-application and then Environment Overview.

<img width="1908" height="803" alt="image" src="https://github.com/user-attachments/assets/6bc606a2-3178-42a9-9fae-4f95a5498aae" />

* Click on CONFIG MAPS and and then Add ConfigMap

<img width="1435" height="643" alt="image" src="https://github.com/user-attachments/assets/fd9df9f7-2119-4999-9986-d8ba728e2af5" />

* Select the Upload a file against a Key. Enter the Key name e.g.:employee.cfg and upload a file with the below context e.g.:config.yaml.

---
elasticsearch:
  enabled: true
  host: http://<Update your service name of your db>:9200
  username: elastic
  password: elastic

employee:
  api_port: "8083"

<img width="1460" height="669" alt="image" src="https://github.com/user-attachments/assets/99c34536-8eac-462f-9ea7-f63d7a5fca16" />

* Click on Save.

* To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

<img width="1573" height="735" alt="image" src="https://github.com/user-attachments/assets/9c098a55-797a-460b-92ea-c48a274a907f" />

* Fill in the Required Details for Deployment section and Access Level and click on Continue.

  * Service Name: your-teamname-application-dev-dev # This name will come automatically

  * Image Name: your-teamname-application/dev/dev # This name will come automatically

  * Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  * Desired Replica Count: 1 # This name will come automatically

<img width="1908" height="806" alt="image" src="https://github.com/user-attachments/assets/d541bc50-b569-48de-81b2-43bf69de04ec" />

* Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database

* Name: ot-employee

* Port: 8083

* Target Port: 8083

* Click on Update and then Continue.

<img width="1920" height="877" alt="image" src="https://github.com/user-attachments/assets/2e651189-34f2-47c8-b906-1afa89907dd3" />

* Fill in the Required Details for Request Quota and click on Continue.

  * Request Memory Quota: 300

  * Request CPU Quota: 300

  * Limit Memory Quota: 1500

  * Limit CPU Quota: 1500

<img width="1903" height="787" alt="image" src="https://github.com/user-attachments/assets/33bd7ef6-8ff8-44f3-ae5a-67a50bc6471b" />

* Enter the provided ConfigMap details and then click on Continue.

  * ConfigMap Name: employee-cfg

  * Volume Mount Path: /root/config

<img width="1910" height="801" alt="image" src="https://github.com/user-attachments/assets/2dc258e3-5c4d-496d-96e9-0d47637a8ad3" />

* Enter the provided Raw Key Value Pair in Env Variables and then click on Continue.

  * Key: CONFIG_FILE

  * Value: /root/config/config.yaml

<img width="1906" height="870" alt="image" src="https://github.com/user-attachments/assets/83c41278-a45d-4583-979d-d60190073e17" />

* Enter the readiness health check provided details below and then click on Continue.

  * Execution Type: URL or Path

  * URL or Path: /employee/healthz

  * Port: 8083

  * Delay: 20

  * Period: 5

  * Timeouts: 10

  * Failure: 3

<img width="1913" height="856" alt="image" src="https://github.com/user-attachments/assets/790f270d-e543-43ba-b495-445494158653" />

* Leave rest of the values as default and then click on Submit.

<img width="1913" height="816" alt="image" src="https://github.com/user-attachments/assets/3e60c36c-c638-48ea-b7a6-5a4be3d83d81" />

* Let's deploy the image

* Click on Deploy icon, select tag and Click on Trigger Deploy button.

  * tag: latest

<img width="1631" height="736" alt="image" src="https://github.com/user-attachments/assets/1423131f-d7af-4e28-b63c-0b5321edf366" />

* For checking the running status of your deploy details. Click on History.

<img width="1552" height="716" alt="image" src="https://github.com/user-attachments/assets/bd746d72-4514-4e31-a732-5afcbc33cbd3" />

* After clicking on deploy and then on the latest build. You can see the logs.

<img width="1920" height="799" alt="image" src="https://github.com/user-attachments/assets/1a61ed3f-28ae-4dba-a784-9ab856079993" />

* You can also visualize your pod deployment by clicking on Monitoring icon.

<img width="1797" height="497" alt="image" src="https://github.com/user-attachments/assets/bd8da3da-759e-455c-94bb-fded09cfd260" />


<img width="1914" height="873" alt="image" src="https://github.com/user-attachments/assets/644f622b-112c-436a-af57-fe3b0c6b3837" />

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD..