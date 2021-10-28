## Saral v1.0 Android App bundling

1. cd %FRONT_END_FOLDER%/SaralApp/android

>>  `gradlew clean`

2. cd %FRONT_END_FOLDER%/SaralApp

>>  `npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output`

>>  `android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res`

3. cd %FRONT_END_FOLDER%/SaralApp/android

>> `gradlew assembleDebug`


2. steps for release version =>

cd android

gradlew assembleRelease   
 
------------ if assets error then try this command-------------------

gradlew assembleRelease -x bundleReleaseJsAndAssets