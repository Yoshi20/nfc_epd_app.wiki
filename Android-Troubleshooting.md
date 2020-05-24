This guide assumes you want to use `react-native run-android` with a physical device - of course you can always try building in Android Studio, or target an emulator

Before you start make sure you did `npm ci`

1.  Make sure the device is actually connected. Does it show with `adb devices`? Sometimes it does but cannot be used still. `adb reverse tcp:8081 tcp:8081` may fix this, if not disconnect it, attach again. If you can access it with the "Android File Transfer" program (on macOS), it definitely works.
2. Does your RN project use version 0.60+ ? If not you may have to `npx jetify` to transform native code
3. Clear gradle caches `rm -rf ~/.gradle/caches`
4. Clear build folder `rm -rf android/app/build`
5. Clean gradle `cd android && ./gradlew clean && cd ../`
6. Try again

Still not working? That's too bad.

If nothing of the above works, you can also try to build the app in Android Studio, if it works there, try building it with the CLI again, sometimes this fixes it.


Specific Problems

>  Unable to strip library ABC due to missing strip tool for...

https://stackoverflow.com/questions/53437653/android-studio-missing-strip-tool

Install the "NDK (Side by side)" tool from Android Studio => Tools => SDK Manager => SDK Tools


> Dependency troubles

https://jolicode.com/blog/handling-dependencies-conflict-and-locking-in-react-native

TLDR: `./gradlew app:dependencies` can be used to get a list of the dependencies. Then you can search for the failing/duplicate dependency. What you need to do then depends, the link may help you.

> Execution failed for task ':app:mergeDexDebug'.

https://stackoverflow.com/questions/60310873/execution-failed-for-task-appmergedexdebug-firestore-flutter/60311131#60311131

TLDR: `multiDexEnabled true` in `android/app/build.gradle` in android.defaultConfig - maybe also need to add `com.android.support:multidex:X.Y.Z` to dependencies

