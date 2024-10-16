# Application Release Process on Google Play Store

## Prerequisites

Before starting, ensure you have access to the following accounts:
- **Google Developer Console**
- **AWS**

If you don't have the credentials, please contact the admin to obtain access.

## Steps to Create and Deploy the Bundle

1. **Creating the Bundle for Deployment**
   - Manually run the **deployment workflow**.
   - Select the deploy workflow.
   - You will be prompted to choose the environment for release and to enter the version code. **Make sure your version code is higher than the one already deployed on Google Play**.
   - Wait for the bundle to be deployed on **S3**.
   - In the workflow steps, you’ll see "Deploy bundle and APK to S3." Open this step to view the uploaded bundle. The bundle will be prefixed with the environment name followed by the SHA. Here's an example:  
     `prod-2dab48f09970dcc42a4bbcdcf7ac0b8ac86a229e.aab`

2. **Downloading the Bundle from S3**
   - Search for the file in the **mobile-bpartners** bucket on S3 and download it.

3. **Uploading to Google Play Console**
   - Go to the **Google Play Console** page and select Bpartners app.
   - In the **Release** section, select **Production**, then click **Create new release**.
   - Upload your bundle (`.aab`), submit it, and wait for the review.
You can see details [here](https://github.com/b-partners/bpartners-mobile/wiki/WI%3A-How-to-make-release-on-google-play)

__Once you send it for review, don’t forget to check the console. When the status changes to 'Ready to Publish,' you need to upload these changes manually. Only then will the application be updated in Google Play.__