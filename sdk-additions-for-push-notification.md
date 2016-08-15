Android details

Compilation

As of version 1.3.0 the plugin has been switched to using Gradle/Maven for building.

You will need to ensure that you have installed the following items through the Android SDK Manager:

Android Support Library version 23 or greater
Local Maven repository for Support Libraries (formerly Android Support Repository) version 20 or greater
Google Play Services version 27 or greater
Google Repository version 22 or greater
android support library

For more detailed instructions on how to install the Android Support Library visit Google's documentation.

Note: if you are using an IDE to like Eclipse, Xamarin, etc. then the Android SDK installed by those tools may not be the same version as the one used by the Cordova/PhoneGap CLI while building. Please make sure your command line tooling is up to date with the software versions above. An easy way to make sure you up to date is to run the following command:

android update sdk --no-ui --filter "extra"