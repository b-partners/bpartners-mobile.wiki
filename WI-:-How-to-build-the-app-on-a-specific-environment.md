Here we are going to see how to build the app on a specific environment.

# Requirements
### 1 - SSM Variables 
First, make sure that the following variables are correctly set in AWS SSM Parameter Store (the '$Env' value will be according to the environment) : 
* API_URL in /bpartners/mobile/${Env}/API_URL
* SUCCESS_URL in /bpartners/mobile/${Env}/SUCCESS_URL
* FAILURE_URL in /bpartners/mobile/${Env}/FAILURE_URL
* SWAN_URL in /bpartners/mobile/SWAN_URL
* CLIENT_ID in /bpartners/mobile/${Env}/SWAN_CLIENT_ID
* CLIENT_SECRET in /bpartners/mobile/${Env}/SWAN_CLIENT_SECRET
* SENTRY_ENV in /bpartners/mobile/${Env}/SENTRY_ENV
* SENTRY_DSN in /bpartners/mobile/SENTRY_DSN
* AUTHORIZATION_ENDPOINT in /bpartners/mobile/AUTHORIZATION_ENDPOINT
* TOKEN_ENDPOINT in /bpartners/mobile/TOKEN_ENDPOINT

### 2 - GITHUB secrets
Then you should also have the following parameters to be set in GitHub secrets : 
* AWS_ACCESS_KEY_ID
* AWS_SECRET_ACCESS_KEY
* AWS_REGION
* BROWSERSTACK_USERNAME
* BROWSERSTACK_ACCESSKEY
* KEYSTORE
* APP_UPLOAD_STORE_FILE
* APP_UPLOAD_STORE_PASSWORD
* APP_UPLOAD_KEY_ALIAS
* APP_UPLOAD_KEY_PASSWORD

# Build the app
Once you finish the previous steps, go to actions > deploy, click on Run workflow, choose the OS and the environment: 
1. OS : you can choose between Android or iOS (it is required)

![image](https://user-images.githubusercontent.com/98632897/209811773-a560e09b-d180-4c1f-b4c1-fb16362e8991.png)

2.Environment: you can choose either dev, either preprod, either prod (this is also required)

![image](https://user-images.githubusercontent.com/98632897/209811952-ff530320-4d17-4d98-a97f-e70e6d005ca6.png)


# Outputs
Once the workflow successfully finished, you can get your app from AWS S3, in : 
* mobile.bpartners/android/debug-bundle/ for the bundle app (.aab) built from dev
* mobile.bpartners/android/debug-apk/ for the the apk built (.apk) from dev
* mobile.bpartners/android/preprod-bundle for the bundle app (.aab) built from preprod
* mobile.bpartners/android/preprod-apk for the apk build (.apk) from preprod
* mobile.bpartners/android/release-bundle for the bundle app (.aab) built from prod
* mobile.bpartners/android/release-apk for the apk built (.apk) from prod 