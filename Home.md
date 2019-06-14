Add this in your root `build.gradle` file (**not** your module `build.gradle` file):

Then, add the library to your module `build.gradle`
```gradle
dependencies {
    implementation 'me.toptas.fancyshowcase:fancyshowcaseview:LATEST.RELEASE.VERSION'
}
```

NOTE: `.fitSystemWindows(true)` MUST be added to builder parameters if your root view has `android:fitsSystemWindows="true"`