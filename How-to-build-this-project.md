# Get the source
1. Git with LFS is required, for instance included with Git for Windows since 2.12
Do not forget to run "git lfs install" after installation.

2. Run the following command to get all submodules:

   git submodule init && git submodule update

# Android Studio
To build with Android Studio:

1. Download Android studio here:
    
   http://developer.android.com/sdk/installing/studio.html
        
2. When Android Studio is started, choose import project and pick the build.gradle 
       file inside the runnerup folder.
    
3. If Android Studio asks about what gradle to use, choose "gradle wrapper".
    
4. Let Android Studio sync the project
    
5. Press on the play button and the project should compile and deploy to your 
       device!

# mapbox

The route or path of an activity or workout is displayed via the [Mapbox Map SDK](https://docs.mapbox.com/help/tutorials/first-steps-android-sdk/#create-an-android-studio-project).
You will need a [mapbox account](https://www.mapbox.com/signup/) and an [access token](https://docs.mapbox.com/help/how-mapbox-works/access-tokens/) to build the app with a map view included.
Choose as scope of the token `styles:read` and `fonts:read` (should be enough).
Create the file `mapbox.properties` in the root of your project and put there your token you've created for runnerup:
```
mapboxAccessToken="<token>"
```
See also the build configuration file `app/build.gradle` where the `mapbox.properties` file is read.

# Netbeans
NetBeans IDE is not officially supported, this guide is not maintained. See the Android Studio for more details.

1. Make sure the Android (NBAndroid) and Android Gradle Support plugins are 
       installed in the IDE

2. Open NetBeans IDE and then open the project RunnerUp

3. Expand Subprojects and open "app"

4. On project "app" right-click and choose Build
       The built .apk are under app/build/outputs/apk/

5. Additional tasks such as install to device are under right-click and choose 
       Tasks

# Eclipse
Currently developing with Eclipse is broken, due to changes made for android wear. Patches that restore eclipse but keeps android wear structure is welcome.