## Configure Codemagic sigin

## Make a virtual machine with macOS for installing Xcode and change the Runner configuration

1. Open <flutter-root>/ios/Runner.xcworkspace 

    To view your app’s settings, select the Runner project in the Xcode project navigator. Then, in the main view sidebar, select the Runner target.
    Select the General tab. It may be selected already

2. Verify the most important settings.
In the Identity section:
    * Display Name
        The display name of your app.
    * Bundle Identifier
         The App ID you registered on App Store Connect.

In the Signing & Capabilities section:

Uncheck Automatically manage signing I think codemagic needs to make this manual, but not sure.
