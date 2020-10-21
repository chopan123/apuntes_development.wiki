## Configure Codemagic

### Connect Codemagic to your repository

### Configure Codemagic code signing
Select your app, then go to Publish and then configure it

### Configure AppStore Connect
Check Enable App Store Connect publishing
Fill your Apple ID

go to https://appleid.apple.com/

On the security section click con Generate Password, under APP-SPECIFIC PASSWORD

## Make a virtual machine with macOS for installing Xcode and change the Runner configuration

1. Open <flutter-root>/ios/Runner.xcworkspace 

    To view your app’s settings, select the Runner project in the Xcode project navigator. Then, in the main view sidebar, select the Runner target.
    Select the General tab. It may be selected already

2. Verify the most important settings.
In the Identity section:
    * Display Name: The display name of your app.
    * Bundle Identifier: The App ID that it is going to be used by codemagic and Firebase (shit I have to change that Maybe not).

3. In the Signing & Capabilities section:
    * Uncheck Automatically manage signing I think Codemagic needs to make this manual, but not sure.

4. In Team Select you Apple ID account linked to the team that is going to upload

5. In the deployment info section: 
    * Target device: I got a warning saying that my target device was 9.0 but project said 8.0. Not sure if It is a real problem, but I got rid of those warnings.

6. Update app version:
I am also not sure but I updated the build version to 1.0.0+1 (or whatever other version)
    * To update it, navigate to the pubspec.yaml file and update the following line:

```version: 1.0.0+1```
    * Then run `flutter packages get`

    * Run `flutter build ios` even if it fails (It overrides the version in other files, even if it fails)

8. Modify with Xcode Runner -> Flutter -> AppFrameworkInfo.plist and choose Minimun OS Version
