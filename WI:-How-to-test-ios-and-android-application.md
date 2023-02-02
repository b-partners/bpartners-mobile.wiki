***
 ### 1. REQUIREMENTS ✨
* You must have access to the mac, if you don't have it yet, click [here](https://github.com/b-partners/bpartners-mobile/wiki/WI:-How-to-connect-to-a-mac-in-EC2) , and follow the steps mentionned.

* You also need the CI_ACCESS_TOKEN to run the tests

* Make sure that your simulator's langage is French

 ### 2. **ANDROID e2e test** ✨: 
* Install dependencies
* cd android && ./gradlew clean
* cd .. 
* npm run build:android:debug:e2e
* npm run test:android:debug:e2e

 ### 3. **IOS e2e test** ✨: 
* Make sure that the dependencies are properly installed
* cd ios 
* rm -rf Pods build Podfile.lock
* pod install
* npm run build:ios:debug:e2e
* npm run test:ios:debug:e2e