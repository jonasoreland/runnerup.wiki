# Android Studio
Building with Android Studio is quite easy. Just follow these steps:

    0. Git with LFS is required, for instance included with Git for Windows since 2.12
       Do not forget to run "git lfs install" after installation.

    1. Run the following command to get all submodules:
    
        git submodule init && git submodule update
        
    2. Download Android studio here:
    
        http://developer.android.com/sdk/installing/studio.html
        
    3. When Android Studio is started, choose import project and pick the build.gradle 
       file inside the runnerup folder.
    
    4. If Android Studio asks about what gradle to use, choose "gradle wrapper".
    
    5. Let Android Studio sync the project
    
    6. Press on the play button and the project should compile and deploy to your 
       device!

# Netbeans
NetBeans IDE is not officially supported, this guide is not maintained. See the Android Studio for more details.

Building with NetBeans IDE is quite easy. Just follow these steps:

    1. Run the following command to get all submodules:
        git submodule init && git submodule update

    2. Make sure the Android (NBAndroid) and Android Gradle Support plugins are 
       installed in the IDE

    3. Open NetBeans IDE and then open the project RunnerUp

    4. Expand Subprojects and open "app"

    5. On project "app" right-click and choose Build
       The built .apk are under app/build/outputs/apk/

    6. Additional tasks such as install to device are under right-click and choose 
       Tasks

# Eclipse
Currently developing with Eclipse is broken, due to changes made for android wear. Patches that restore eclipse but keeps android wear structure is welcome.