 ### 1. How to codesign the application

Note: We need to provide Certificate Signing Request, App ID, and provisioning profile to sign the app in xcode

### 2. Generate Certificate Signing Request:
> - Open Xcode Keychain Access (You can find it in your launchpad)
> - From the top menu bar, open keychain access -> Certificate Assistant -> Request a certificate from certificate authority
> - Fill in the Certificate Information form. Leave the CA Email Address field empty. Select the option Saved to disk. Then, click on Continue.
> - Done

### 3. Create the certificate in apple developer account
> - Go to the app developer portal sign in using (our app id and password)
> - Select the Certificates, IDs & Profiles option from the left menu on the Dashboard.
> - Under the certificate, click + button to add new certificate
> - Select ios distribution and continue 
> - Click on choose file and upload the Certificate Signing Request (CSR) that we generated previously.
> - Download it to the machine
> - Double click on the downloaded certificate to add it to the local device’s Keychain..
> - You will have to supply a Certificate Password for securing the certificate. 

PS: our keychain password is stored in AWS SSM: "/bpartners/dev/apple-store/keychain-access/password"

### 4. Register an app ID:
> - Go to the identifiers, in the left menu and create identifers
> - Select app ID
> - Enter the description of the app and the bundle id, continue
bundle id: app.bpartners
> - then register

### 5. Create provisionning profile:
> - on the left menu, click on profiles and create a new profile
> - click on app store, continue
> - Select the App ID that we had registered previously from the drop-down list, and click on Continue.
> - Select a Distribution Certificate with which the app was signed, and click on Continue.
> - Enter a friendly Provisioning Profile Name for identifying the profile in the Apple Developer Portal. Click on Generate.
> - Download the provisionning profile to the machine

### 6. XCODE SIGNING:
> - Open the project using xcode
> - Select the root project directory, click on target and go to the Signing and Capabilities tab.
> - Automaticaly signing

### 7. App store connect:
> - Log in to app store connect
> - Go to my apps
> - Create a new app
> - Fill the form and create it

### 7. Upload the app using xcode: 

**Note: App icons should not be transparent or contain alpha channel, Check if the AppIcons in bpartners-mobile/ios/BpartnersMobile/Image.xcassets are not transparent or contain alpha channel**

> - Product -> Destination -> any ios device
> - From the top menu, go to Product > Archive.
> - This will open a dialog box displaying all the archives that you’ve created in the past.
> - Select the recent build that you want to upload to App Store Connect, and click on Distribute App.
> - Manually sign in, select the valid certificate and provisioning profile.

**Note: Certificate, app id, provisionning profile are still valid, you can just download the provisionning profile and add the keychain in your keychain list,you can sign immediately the app and distribute it to the store. **



