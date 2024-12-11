# Gradle Build Configuration for Multiple App Variants

This documentation provides a comprehensive guide to managing multiple Android applications using Gradle. It consolidates branches into a single project structure, enabling efficient management and deployment of app variations.

---

## Objectives

- Centralize the codebase by consolidating branches into a unified structure.
- Use Gradle product flavors to build and manage app variations.
- Minimize duplication with shared resources and flavor-specific configurations.

---

## Prerequisites

### Java Development Kit (JDK)
Ensure that the correct Java version is installed and configured:

1. **Download JDK**:
   - Visit the [Oracle JDK download page](https://www.oracle.com/java/technologies/javase-downloads.html).
   - Choose the appropriate installer (e.g., Windows x64).
2. **Install JDK**:
   - Install it to a directory like `C:\Program Files\Java\jdk-XX`.
3. **Set JAVA_HOME**:
   - Update the `JAVA_HOME` environment variable to point to the JDK path.
   - Verify the installation with:
     ```bash
     java -version
     ```

---

## Project Structure

The project uses a modular directory structure for shared and flavor-specific resources:
```
app/ 
└── src/ 
   ├── main/ # Shared resources 
   ├── flavor1/ # Flavor1-specific files 
   ├── flavor2/ # Flavor2-specific files 
   ├── <flavor_name>/ # Other flavor-specific files
```

### Core Shared Resources
These files are shared across all app variations and should be placed in the `main/` directory:
- Common drawables, layouts, and strings.
- Base activities or fragments.

### Flavor-Specific Resources
Each flavor can have its own custom resources:
- `google-services.json`: Place in `src/<flavor_name>/google-services.json`.
- Logos: Place in `src/<flavor_name>/res/drawable/logo.png`.
- Strings: Place in `src/<flavor_name>/res/values/strings.xml`.

---

## Gradle Configuration

### Core Configuration (`build.gradle`)
The `build.gradle` file defines common settings and product flavors. Below is an example:

```gradle
android {
    compileSdk 34

    defaultConfig {
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0.0"
    }

    flavorDimensions "variant"

    productFlavors {
        flavor1 {
            dimension "variant"
            applicationId "com.example.flavor1"
            versionCode 101
            versionName "1.0.1"
            resValue("string", "app_name", "App Flavor 1")
            buildConfigField "String", "FLAVOR_NAME", "\"Flavor 1\""
        }
        flavor2 {
            dimension "variant"
            applicationId "com.example.flavor2"
            versionCode 102
            versionName "1.0.2"
            resValue("string", "app_name", "App Flavor 2")
            buildConfigField "String", "FLAVOR_NAME", "\"Flavor 2\""
        }
    }
}
```
***

## Adding a New App Variant

**To add a new flavor:**

Define the Flavor:

- Add a new entry in the productFlavors section of build.gradle:

```
newFlavor {
    dimension "variant"
    applicationId "com.example.newflavor"
    versionCode 201
    versionName "2.0.1"
    resValue("string", "app_name", "App New Flavor")
    buildConfigField "String", "FLAVOR_NAME", "\"New Flavor\""
}

```

**Add Resources:**

**Place the following files in the respective directory:**

- **googleservices.json**: `src/newFlavor/google-services.json`.
- **Logo**: `src/newFlavor/res/drawable/logo.png`.
- **Strings**: `src/newFlavor/res/values/strings.xml`.

**Sync and Build:**

- Sync the project with Gradle files.

**Build the APK using:**
```
./gradlew assembleNewFlavorRelease
```

## Making Changes to an Existing Variant
### Update `build.gradle`:

- Modify the `productFlavors `entry for the desired flavor (e.g., update `versionCode` or `versionName`).

### Edit Resources:
- Update flavor-specific files (e.g., `google-services.json`, `strings`, `logos`).

### Clean and Build:

- Clean the project:
```
./gradlew clean
```
- Build the updated APK:
```
./gradlew assemble<FlavorName>Release
```
### Test:
- Validate the changes in the generated APK.

## Building APKs
### Debug APK
- To build debug APKs for all flavors:
```
./gradlew assembleDebug
```
### Release APK
- To build release APKs for all flavors:
```
./gradlew assembleRelease
```

### Specific Flavor
- To build a specific flavor:

```
./gradlew assemble<FlavorName><BuildType>
```

- Example:
```
./gradlew assembleFlavor1Release
```

## Managing Build Variants
### Gradle automatically combines build types and product flavors to create build variants.
**Example:**

- Flavors: `flavor1`, `flavor2`
- Build Types: `debug`, `release`

**Resulting Variants:**

- `flavor1Debug`
- `flavor1Release`
- `flavor2Debug`
- `flavor2Release`

**Select Build Variant**

In Android Studio:

1. Navigate to Build > Select Build Variant.
2. Choose the desired build variant.

## Debugging Builds
### Use Gradle logs for troubleshooting:

**Info Logs:**
```
./gradlew assembleDebug --info
```
**Debug Logs:**
```
./gradlew assembleDebug --debug
```

## Cleaning the Project
**Ensure a fresh build by cleaning the project:**
```
./gradlew clean
```
## Listing Build Variants
**To view all available build variants:**
```
./gradlew tasks
```
Look under the assemble tasks for build variants.

## Excluding Flavor-Specific Files
**To exclude specific files for a flavor:**

```
sourceSets {
    flavor1 {
        java {
            exclude 'com/example/shared/MainActivity.java'
        }
    }
}
```

## Dynamically Apply Google Services
**Ensure the correct google-services.json file is applied:**

```
afterEvaluate {
    android.applicationVariants.configureEach { variant ->
        def flavorName = variant.flavorName
        def googleServicesFile = file("src/${flavorName}/google-services.json")

        if (googleServicesFile.exists()) {
            println "Including google-services.json for flavor: $flavorName"
            apply plugin: 'com.google.gms.google-services'
        } else {
            println "No google-services.json found for flavor: $flavorName - Skipping Google Services"
        }
    }
}
```
