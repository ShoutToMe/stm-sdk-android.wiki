# Setting up the Shout to Me Android SDK

The following describes how to set up your Android project to use the Shout to Me Android SDK.

## Prerequisites
* A Shout to Me client access token
* A Shout to Me channel ID
* [Android Studio](https://developer.android.com/studio/intro/index.html) and all its dependencies

## Import the Shout to Me SDK into your Project
1. [Download the most recent version of the Shout to Me SDK](https://github.com/ShoutToMe/stm-sdk-android/releases)
2. In Android Studio, navigate to **File > New > New Module**
3. Select **Import .JAR/.AAR Package** then click **Next**
4. Enter the location of the **shout-to-me-sdk-release.aar** file that you downloaded in Step 1. and then click **Finish**

## Dependencies
The Shout to Me Android SDK has the following dependencies:

### Google Play Services
The Shout to Me SDK Android SDK uses [Google Play Services](https://developers.google.com/android/guides/overview) for location and notification functionality.  Add the following to your gradle file in the dependencies section if you have not already integrated to Google Play Services.

```gradle
dependencies {
    ...
    compile 'com.google.android.gms:play-services:9.6.+'
    ...
}
```

If Google Play Services is not installed on a user's phone, certain functionality may not work correctly.  Google Play Services provides a convenient mechanism to prompt the user to install or upgrade their Google Play Services if applicable. The following code provides an example of that mechanism.

```java
GoogleApiAvailability googleApiAvailability = GoogleApiAvailability.getInstance();
int val = googleApiAvailability.isGooglePlayServicesAvailable(this);
if (val != ConnectionResult.SUCCESS) {
    Dialog gpsErrorDialog = googleApiAvailability.getErrorDialog(this, val, 2);
    gpsErrorDialog.show();
}
``` 

### Volley
The Shout to Me SDK utilizes Volley to optimize asynchronous communication with the API service. For more information about volley, see the [Android Volley documentation](https://developer.android.com/training/volley/index.html).  Add the following to your gradle file in the dependencies section to incorporate Volley.

```gradle
dependencies {
    ...
    compile 'com.android.volley:volley:1.0.+'
    ...
}
```

### Amazon Web Services
The Shout to Me SDK utilizes AWS to send push notifications to mobile devices. For more information about the Amazon Android AWS SDK, see the [Amazon mobile SDK documentation](https://aws.amazon.com/mobile/sdk/).   Add the following to your gradle file in the dependencies section to incorporate the Amazon AWS SDK.

```gradle
dependencies {
    ...
    compile 'com.amazonaws:aws-android-sdk-core:2.2.+'
    compile 'com.amazonaws:aws-android-sdk-sns:2.2.+'
    ...
}
```