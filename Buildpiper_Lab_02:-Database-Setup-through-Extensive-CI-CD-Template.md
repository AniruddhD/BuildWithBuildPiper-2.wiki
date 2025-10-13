# Database Setup

As we are already done with the Basic CI/CD. Let's move ahead with the Extensive CI/CD. We will use the [Repo Link](https://github.com/opstree/OT-Microservices).

## Let's Begin

In this section of the lab, we'll onboard the teamname-database service under your team-application.

Prerequisites

  * Team-Application

  * Setup Repo Integration

  * Setup Environments

  * Setup Service

Follow the steps below for onboarding the application.

## Build

* Go to your team-application and click on Edit.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/701f88c6-0d7c-49fc-a813-603723f63d24" />

* Select Extensive-CI template from the dropdown and Click on Save & Continue.

<img width="1511" height="738" alt="image" src="https://github.com/user-attachments/assets/f07a87c6-d59b-4024-a9b1-ef5023f299ba" />

* You can validate your updated job template once it is updated. You can click on Build and then Trigger Build.

<img width="1491" height="728" alt="image" src="https://github.com/user-attachments/assets/ec2cd37d-b803-4c31-9875-42d2a9bfa6f7" />

* Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

<img width="1521" height="720" alt="image" src="https://github.com/user-attachments/assets/7b85c5bc-5852-4e54-a4d3-0c30b4b174c9" />

* As we can see that our Build Job completed successfully.

<img width="1920" height="824" alt="image" src="https://github.com/user-attachments/assets/a84f16a8-6305-423e-bfcb-6083afd3e04c" />

## Deployment

* Click on Deploy icon, select tag and Click on Trigger Deploy button.

  * tag: latest

<img width="1578" height="734" alt="image" src="https://github.com/user-attachments/assets/016f5f50-b46e-4318-82cf-5158f34867b9" />

* For checking the running status of your deploy details. Click on Deploy${BuildNumber}.

<img width="1526" height="731" alt="image" src="https://github.com/user-attachments/assets/a4206d3e-7af2-4bd5-8d8f-ed5f9f1227c4" />

* You can see the logs.

<img width="1920" height="801" alt="image" src="https://github.com/user-attachments/assets/0e716876-e96d-426c-ab82-b1884bcdc62e" />

* You can also visualize your pod deployment by clicking on the Monitoring icon.

<img width="1591" height="738" alt="image" src="https://github.com/user-attachments/assets/09062b7d-fe93-467a-9f8b-328f575574ff" />

<img width="1914" height="872" alt="image" src="https://github.com/user-attachments/assets/06e71699-cec0-40ff-9f1b-d134236213c0" />

## Hurrayy!!! Microservice Build and Deployment has been done with the Extensive CI/CD.