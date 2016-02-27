## AAR file repository on Github

### Producer (AKA Happening Lib)
1. Change `version = 'x.x.x'` in `Happening/happening/build.gradle` to the correct version.
2. Run `./gradlew clean build uploadArchives` in terminal
3. If everything goes smooth there should be a `x.x.x` folder under `Happening/maven-repository`

### Consumer (AKA your app that wants Happening Lib)

#### Step 1
In your base `gradle.build` file (the one in project root), add this:
```
maven { url "https://github.com/ztory/happening/raw/master/maven-repository/" }
```
So that it will look something like this:
```
allprojects {
    repositories {
        jcenter()
        mavenCentral()
        maven { url "https://github.com/ztory/happening/raw/master/maven-repository/" }
    }
}
```

#### Step 2
In your apps `build.gradle` add this:
```
compile 'com.ztory.lib.happening:happening:0.9.0'
```