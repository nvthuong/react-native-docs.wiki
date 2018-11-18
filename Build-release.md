# Android

## First off, bundle.

Go to the project directory cd

Start the react-native packager if not started

Download the bundle to the asset folder:

`$ curl "http://localhost:8081/index.android.bundle?platform=android" -o "android/app/src/main/assets/index.android.bundle"`

(Thanks: [https://github.com/facebook/react-native/issues/2743#issuecomment-140697340](https://github.com/facebook/react-native/issues/2743#issuecomment-140697340))

Note: make sure there is assets folder under android/app/src/main beforehand, and check if there is any error in the packager terminal window after curl.

## Secondly, compile the release version.

cd to `{YOUR_PROJECT}/android`

Build release version

`$ ./gradlew assembleRelease`

## Thirdly, sign the apk.

To generate keystore

`$ keytool -genkey -v -keystore my-keystore.keystore -alias name_alias -keyalg RSA -validity 10000`

To sign an apk

`$ jarsigner -verbose -keystore <path of my-keystore.keystore> <path of apk>  alias_name`

To zip align an apk

`$ zipalign -f -v 4 <your.apk >  <your_aligned.apk>`

(Thanks: [http://stackoverflow.com/questions/26828372/how-to-sign-a-modded-an-apk-on-a-mac-with-apktool](http://stackoverflow.com/questions/26828372/how-to-sign-a-modded-an-apk-on-a-mac-with-apktool))

## Lastly, install apk to the device.

Connect your phone to computer

Install apk

`$ adb install {PATH_TO_APK}`

Visit [http://facebook.github.io/react-native/docs/signed-apk-android.html](http://facebook.github.io/react-native/docs/signed-apk-android.html) for more details on generating signed APK

Referent from: [https://github.com/shyjal/reactnative-android-production](https://github.com/shyjal/reactnative-android-production)


#IOS

## terminal: 
`react-native bundle --entry-file index.js --platform ios --dev false --bundle-output ios/main.jsbundle --assets-dest ios`
