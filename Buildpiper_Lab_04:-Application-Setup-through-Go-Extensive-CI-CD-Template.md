# Application Setup

As we are already done with the Basic CI/CD. Let's move ahead with the Go-Extensive CI/CD. We will use the [Repo Link](https://github.com/opstree/OT-Microservices).

## Let's Begin

In this section of the lab, we'll onboard the teamname-microservice service under your team-application.

Prerequisites

  * Team-Application

  * Setup Repo Integration

  * Setup Environments

  * Setup Service

Follow the steps below for onboarding the application.

## Build

* Go to your team-application and click on Edit.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/24fcd2dd-fdea-4ae6-b528-0bcf7714dd52" />

* Select Go-Extensive-CI template from the dropdown and Click on Save & Continue.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/320deffa-a5b4-4de3-962a-ab0df48ac273" />

* You can validate your updated job template. You can click on Build and then Trigger Build.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/45f78886-6b6b-415b-817f-29e35a0457f5" />

* Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/2b394c76-83a1-40c5-856f-3a901affa1f2" />

* As we can see that our Build Job completed successfully.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/73899b96-82a5-4169-a3e8-6b5059ba9f20" />

## Deployment

* Click on Deploy icon, select tag and Click on Trigger Deploy button.

  * tag: latest

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/e1e227f9-2546-4bed-9f99-db99c7ca2092" />

* For checking the running status of your deploy details. Click on History.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/bcddb5e3-b0c8-4db0-9cf0-6c41d5d96d1c" />

* After clicking on deploy and then on the latest build. You can see the logs.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/a10e8148-fb26-4f78-b20b-2a0e72f87119" />

* You can also visualize your pod deployment by clicking on the Monitoring icon.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/6f2aa431-8253-44a0-b309-56b88df76a2e" />


<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/29653c41-c19c-4609-81f0-5ce504e14aea" />

## Hurrayy!!! Microservice Build and Deployment has been done with the Go-Extensive CI/CD.