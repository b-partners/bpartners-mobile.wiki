# 1. Setting up the environment
> If you encounter any issues after running the following command, head up to [Detox official documentation](https://wix.github.io/Detox/docs/introduction/getting-started/#2-macos-only-applesimutils)

## Detox Prerequisites
### 1. Command Line Tools (`detox-cli`)
```
npm install detox-cli --global
```
On the other hand, if you are fine with running Detox commands with `npx detox ...`, you may skip installing `detox-cli`.

### 2. [MacOS Only] `applesimutils`

This tool is **required** by Detox to work with iOS simulators. The recommended way to install [`applesimutils`](https://github.com/wix/AppleSimulatorUtils) is via [Homebrew](https://brew.sh):

```
brew tap wix/brewbrew install applesimutils
```

**Note**
*Make sure to periodically update your version of `applesimutils` to the latest version.*


# 2. Running the test

## 2.1. REQUIREMENTS ✨
* You must have access to the mac, if you don't have it yet, click [here](https://github.com/b-partners/bpartners-mobile/wiki/WI:-How-to-connect-to-a-mac-in-EC2) , and follow the steps mentioned.

* You also need the CI_ACCESS_TOKEN to run the tests

* Make sure that your simulator's language is French

* Make sure that the dependencies are properly installed
	```
	npm i --legacy-peer-deps
	```


## 2.2. ANDROID e2e test ✨: 

**Build the app for testing**
```
cd android && ./gradlew clean
cd .. 
npm run build:android:debug:e2e
```
**Run the test**
```
npm run test:android:debug:e2e
```
## 2.3. IOS e2e test ✨: 

**Build the app for testing**
```
cd ios 
rm -rf Pods build Podfile.lock
pod install
npm run build:ios:debug:e2e
```
**Run the test**
```
npm run test:ios:debug:e2e
```
