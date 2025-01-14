# Azure App Service Deployment Guide

## Initial Setup

1. Log into Azure Portal (portal.azure.com)
2. Navigate to App Services
3. Click "Create" -> Web app

## Basic Configuration

1. Select subscription and resource group
2. Configure basic settings:
   - Enter unique app name (this will be part of the url)
   - un-check "Secure unique default hostname"
   - Publish -> select "code"
   - Select runtime stack  "NET 6 LTS"
   - Choose operating system "windows"
   - Select region, for dev and uat is West US 2
   - Select App Service Plan tier (if new windows plan)

![image](https://github.com/user-attachments/assets/445d7033-3ccb-498d-b484-7396a618707c)


###  Networking 

   - Click next to open Networking tab.
   - Enable public access -> select "on"

###  Monitor + Secure 

   - Click next to open monitor tab.
   - Click enable application insights -> yes.
   - Create new Application Insights .

###  Create App Service

Click Review + Create , wait for the deployment finishes.


## Virtual Network Integration Setup

1. Navigate App Service on the left menu select Settings -> Networking section
2. Select Outbound traffic configuration -> Virtual network integration -> Not configured
3. Click "Add virtual network integration"
4. Configure VNet settings:
   - Select existing VNet used by Sanjel
 
![image](https://github.com/user-attachments/assets/0d97617f-b354-4f9c-911d-6145ea44ff53)
![image](https://github.com/user-attachments/assets/2ddeb361-b652-45aa-9343-a2aba4717188)


## Environment Variables Configuration

1. Navigate App Service on the left menu select Settings -> Environment variables
2. Select "App settings" or "Connection strings" tab
3. Click "Add" for each variable:
   - Set Name and Value

![image](https://github.com/user-attachments/assets/e4d35ba5-60c1-43fa-bc6d-65dc561410b2)


## Deployment with GitHub Workflow

1. Navigate App Service on the left menu select Overview 
   - Click on "Download publish profile"
   - Save the content of the file as a secret in a GitHub repository, copy the file's content, navigate to the repository settings, go to "Secrets and variables" under the "Security" section.

![image](https://github.com/user-attachments/assets/e1291adf-a746-4cde-a8fd-31d076864131)


## Clonning existing app


Select an app service in the same resource as group the new App service to clone