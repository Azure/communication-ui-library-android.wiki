## APK Size Breakdown

An investigation was carried out to assess the current size of the Calling Composite Demo app.
The memory investigation was conducted according to the following process: 

* Created Android sample application and measured APK size. 
* Included Mobile UI calling library dependency into sample application by excluding transitive dependencies (Fluent UI + Calling SDK) 


Raw File Size (APK Size) represents the unzipped size of the entity on disk while Download Size represents the estimated compressed size of the entity as it would be delivered by Google Play.  Note that these results were obtained based on [Beta.1](https://github.com/Azure/communication-ui-library-android/releases/tag/v1.0.0-beta.1), so the latest sizes may have increased over time as new features are added.<br/>
<br/>

| Dependencies  | APK Size |   |   |   |   |   | Download Size |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  | Universal | x86 | x86_64 | armeabi-v7a | arm64-v8a |   | Universal | x86 | x86_64 | armeabi-v7a | arm64-v8a
Empty App | 3.1 | 3.1 | 3.1 | 3.1 | 3.1 |   | 2.3 | 2.3 | 2.3 | 2.3 | 2.3
CallingUI library added | 56.2 | 19.3 | 19.3 | 17.5 | 19.1 |   | 54.7 | 18.2 | 18.3 | 16.4 | 18
Chat SDK added | 13.5 | 7.5 | 7.5 | 7.1 | 7.4 |   | 12.7 | 6.7 | 6.8 | 6.3 | 6.6
CallingUI library + ChatSDK added | 57.4 | 20.5 | 20.5 | 18.7 | 20.3 |   | 55.9 | 19.4 | 19.4 | 17.6 | 19.2
  |   |   |   |   |   |   |   |   |   |   |  
<br/>

*Note: no size optimization/minification is enabled.

To provide another perspective, an [open source visual tool](https://github.com/spotify/ruler) was also used to provide breakdown of the application size by component. The results are illustrated below (without any code obfuscation applied) 

<img src="https://user-images.githubusercontent.com/27473340/164125177-51819aa3-1b75-408b-b5b8-7b1b0d5db567.png" width="600"><br/>


Based on the above size breakdown diagram, we can see that the main contributor to the overall app size is the Calling SDK.  <br/>




## How to Reduce Application Size

There are 2 approaches to reducing application size.  The first is the [Split APK](https://developer.android.com/studio/build/configure-apk-splits) approach, which essentially means you need to build an APK targeted for one specific CPU architecture and/or screen density combination in order to achieve size reduction.<br/>
There is another approach, which is to build for the new [Android App Bundle (AAB)](https://developer.android.com/guide/app-bundle) format. With the AAB approach, you are building all the components at build time and then afterwards, bundling (ie. Combining) a specific configuration (ie. Screen density, and CPU architecture, etc) for the specific device at load time in order to achieve your size reduction.  The diagram below (taken from the Android developer website) visually explains the AAB approach nicely.<br/>

<img width="700" alt="aab_format-2x" src="https://user-images.githubusercontent.com/27473340/164121639-20258d1c-1528-4368-8f40-6c9b7ec28e75.png">

The AAB approach lays the foundation to support many other features (such as Android’s equivalent to iOS App Clips called Instant Apps) but for now, we will focus only on the size optimization aspect of AAB files.  

So, when you build an AAB file, you are actually building all the same components that an APK file uses. The main difference between the split APK approach and the AAB approach is that with the split APK approach, you will be building multiple APK’s, so the developer will incur some overhead to manage the different APK’s targeted to different CPU architectures. However, with the AAB approach, that will all be managed by Google Play store. 

The AAB approach is better than the Split APK approach because the burden of version management is eliminated. 

There are 3 steps to reducing the app size of the Calling Composite Demo App. 


The first step was to adopt the AAB approach as the recommended format to all customers.  Most developers will be more accustomed to building an APK and for debug builds, that is still the preferred approach.  However, for Production releases and certainly for Google Play store releases, building AAB is the preferred artifact.  For pre-existing apps already on the Play store, this is not mandatory, so there will need to be a bit of education and training to switch to publishing as AAB. 

| Format/Approach  | Original APK | Split APK | AAB |
| --------- | ------------------- | --------- | ------------------- | 
| App Size<br/> (Samsung GS10)<br/> API30 | <img src="https://user-images.githubusercontent.com/27473340/164127911-339d8460-dd3f-4893-9e7e-7d71d50db794.jpg" width="200"> | <img src="https://user-images.githubusercontent.com/27473340/164279443-d86d12d9-9031-416f-b9be-47cab9c9ed11.jpg" width="200"> | <img src="https://user-images.githubusercontent.com/27473340/164279636-8582ced1-b36d-4f37-a226-ac91fb0cdd88.jpg" width="200">

Starting from the original size of 99.72 Mb APK size, we can shrink the app size down to around 60 Mb by using the AAB format.  Further reductions in code size will involve using the code shrinking and obfuscation tool R8, and also investigations in the Calling SDK side. 

If the customer is using Android Studio, then building an AAB is straightforward: 

<img src="https://user-images.githubusercontent.com/27473340/164281099-aa1e44c1-f1ea-4cb7-ae84-591a2349e917.png" width="400">

To build and install from AAB in a CI environment, or from command line, use the script named “installAab.sh” located in the [public preview GitHub repository](https://github.com/Azure/communication-ui-library-android/blob/develop/beta/azure-communication-ui/scripts/installAab.sh). 

To achieve additional size reductions, the second step that is recommended is that the developer customer enable [Android R8](https://developer.android.com/studio/build/shrink-code).  For debug or internal builds, R8 in general does not need to be enabled outside of any troubleshooting purposes.  For any release builds, R8 should be enabled to achieve size reductions.  Because R8 is applied **after** all  source code has been compiled into Java bytecode, the R8 code shrinking process is applicable across all artifacts (Fluent UI, ACS UI Library, java parts of ACSCallingSDK) and 3rd party dependencies.  It is not necessary to apply R8 code shrinking to each library module separately.  This means that the R8 shrinking can be enabled in the `build.gradle` for the application module. When enabling R8, it is also recommended that developer customers also use the R8 configuration file named “[acs-mobile-ui.pro](https://github.com/Azure/communication-ui-library-android/blob/develop/beta/azure-communication-ui/azure-communication-ui-demo-app/acs-ui-library.pro)” provided in the public preview repository. This configuration file contains the R8 settings needed to run with R8 enabled.  This configuration file has been tested and verified to be working with the public Preview project; however, it has not been tested in a Production environment yet.  This configuration file has also been tested with Proguard, a popular 3rd party code shrinking/obfuscation tool for Android.   Proguard and R8 are different tools, but inter-operable, so this same R8 configuration file should also work when enabling Proguard instead of R8.  The difference between Proguard and R8 is illustrated by the following diagram:

Proguard process:<br/>
<img src="https://user-images.githubusercontent.com/27473340/164282448-ec221c6b-6448-4934-b8ac-467e2b07a916.png" width="600"><br/>

R8 process:<br/>
<img src="https://user-images.githubusercontent.com/27473340/164282534-5527247c-b180-41a9-842f-f8700b7f209c.png" width="600"><br/><br/>

Enabling Proguard/R8 is straightforward, just set minify and shrinkResources to true in the buildType block for app module’s build.gradle and be sure to include the proguard/R8 config file “acs-mobile-ui.pro: <br/> 

```
buildTypes { 
    release { 
        minifyEnabled true 
        shrinkResources true 
        proguardFiles getDefaultProguardFile('proguard-android.txt'), 'acs-mobile-ui.pro' 
        signingConfig signingConfigs.release 
    } 
} 
```

A full example demonstrating R8 support can be found in the Public preview GitHub repo. <br/>

## Application Size Reduction Results

The size reductions that can be achieved using Proguard/R8 is illustrated in the following table:
| Format/Approach  | Original APK | APK with<br/> Proguard | AAB | AAB with<br/> Proguard |
| --------- | ------------------- | --------- | ------------------- | ------------------- | 
| App Size<br/> (Google P4a)<br/>API31 | <img src="https://user-images.githubusercontent.com/27473340/164283508-870b3a87-8019-47e7-950a-5b737aa40207.png" width="200"> | <img src="https://user-images.githubusercontent.com/27473340/164283705-a1fb0ef3-0db8-42c7-acaa-8fa6288c4ff7.png" width="200"> | <img src="https://user-images.githubusercontent.com/27473340/164283886-bb4985ba-1c06-4ae2-a35e-2ef7124a8702.png" width="200"> | <img src="https://user-images.githubusercontent.com/27473340/164283936-f03e7c7a-1c5e-4a9e-b5d8-f6cf8cb7ed5d.png" width="200"> |

In the case of the Calling Composite Demo app, the size reductions using Proguard is slightly better than using Android R8.  However, the difference is small, and therefore, either approach (Proguard / R8) is recommended.  
The size reduction can be visualized from another perspective:

<img src="https://user-images.githubusercontent.com/27473340/167454464-469bb6f5-747b-4d68-bebf-fe261debc72b.png" width="600"><br/>
<img src="https://user-images.githubusercontent.com/27473340/167454470-498eab53-483d-4144-88fe-688cedee702e.png" width="600">

<br/>

Based on the above 2 diagrams, we can see that the Calling Composite Library beta.3 version can be reduced in size from 1.1 Mb to 868.2 Kb, or by around 21% using the approach of applying Proguard/R8 to the AAB approach.    <br/>

