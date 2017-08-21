# Installation

Add this in your root `build.gradle` file (**not** your module `build.gradle` file):

```gradle
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```

Then, add the library to your module `build.gradle`
```gradle
dependencies {
    compile 'com.github.faruktoptas:FancyShowCaseView:LATEST.RELEASE.VERSION'
}
```

NOTE: `.fitSystemWindows(true)` MUST be added to builder parameters if your root view has `android:fitsSystemWindows="true"`