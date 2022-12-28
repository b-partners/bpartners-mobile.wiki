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