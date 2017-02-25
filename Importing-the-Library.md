It's very easy to import this module in your android project. Simply add the following repositories to your project level `build.gradle` file:

```groovy
allprojects {
    repositories {
        jcenter()

        maven {
            url = 'https://jitpack.io'
        }
    }
}
```

And add the following dependency to your app level `build.gradle` file:
```groovy
dependencies {
    compile 'com.github.abhishek-tm:google-utilities:1.0.3'
}
```

That's all. Now you are ready to use its features.
