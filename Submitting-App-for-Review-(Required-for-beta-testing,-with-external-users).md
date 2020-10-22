# Tasks
1. Screenshots for iphone and Ipad (2nd, 3rd generation)
2. Change Flutter icon:

    1. The Icon must not have alpha channel
    1. Add flutter_launcher_icons: ^0.7.3 code Plugin to pubspec.yaml

    2. in pubspec.yaml :
        ```
        flutter_icons: 
            image_path: "images/logoapp.png" 
            android: true 
            ios: true
        ```
    3. run commands : 
        1. `flutter pub get`
        2. `flutter pub pub run flutter_launcher_icons:main`
        3. `flutter clean`
        4. `flutter run` (or `install`)


3. Write **promotional text** (Consider SEO)
4. Select Keywords (Consider SEO)
5. Support URL and Marketing URL
6. Description (Consider SEO)
7. Upload a build using Xcode or Codemagic 
8. Set up Content Rights
9. Upload Privacy Policy:
    * Useful web https://app-privacy-policy-generator.firebaseapp.com/

# Other Stuff
1. When using firebase upload the Firebase File using Xcode