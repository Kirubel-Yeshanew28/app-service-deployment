# 🛠 Simulated Manual Steps for App Service Deployment

## Step 1: Create an App Service Plan

- SKU: Free or Basic (for demo)
- Region: Choose closest to your target audience

## Step 2: Create a Web App

- Use App Service Plan
- Runtime stack: Custom / Static HTML

## Step 3: Deploy the App

- Upload the contents of `sample-app/` to Azure App Service via:
  - Azure CLI (`az webapp deployment`)
  - Zip deploy through portal
  - GitHub CI/CD (optional)

## Step 4: Test

- Visit the App URL: `https://yourwebappname.azurewebsites.net`
