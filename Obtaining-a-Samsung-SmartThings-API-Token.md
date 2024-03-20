# Obtaining a Samsung API Token

To interact with the SmartThings API and control your Samsung Smart Monitor programmatically, you can obtain an API access token directly from the SmartThings website. Follow the steps below to generate your API token:

## Step 1: Visit SmartThings Website

1. Navigate to [SmartThings Account Settings](https://account.smartthings.com/tokens).

## Step 2: Log in

1. Log in with your Samsung account credentials.

## Step 3: Generate a Token

1. Click on "Generate new token."
![Generate New API Token](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/75c28b05-2a14-4730-a373-fe2db13ca95e)

2. Choose the scopes for your token based on your requirements. We suggest the following scopes:
   - `r:devices:*` (Read access to devices)
   - `x:devices:*` (Execute commands on devices)
   - `r:locations:*` (Read access to locations)
   - `x:locations:*` (Execute commands on locations)
   
   ![Suggested Scopes](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/9d039fd1-ae59-474c-8b39-927217731944)

3. Click on "Generate token."
4. Copy the generated access token.

![API Token](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/6c31b8a2-61a7-4fcb-8ebe-d4fad9472bc0)

## Step 4: Save the Access Token

1. Save the copied access token in a secure location.
2. You'll need this token to authenticate API requests to the SmartThings API.
