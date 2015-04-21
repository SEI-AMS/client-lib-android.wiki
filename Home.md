# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client/wiki) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android/wiki) (Library for Cloudlet-Ready Apps)
- client-lib (Java REST Client Library)
- android-logger ([SLF4J](http://slf4j.org/) Logger for Android)
- speech-server (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- speech-android (Test client: Speech Recognition Client)

# client-lib-android (Cloudlet Android Library)

A Cloudlet-Ready app is an application that is able to use a service running on a Cloudlet. To the app, this service is composed mainly of an IP adresss and port on which a server for the app is listening. An app needs to use the Cloudlet Android Library (client-lib-android) in order to do this properly. There are two ways an app can accomplish this:

1. By using the library to explicitly look for a service on a nearby Cloudlet, and obtain an IP and port to connect to.

2. By using the library to handle an intent from the [Cloudlet Client](https://github.com/SEI-AMS/cloudlet-client/wiki), which will contain the IP and port to connect to. The Cloudlet Client is an app that can be used to monitor Cloudlets, start services, and start Cloudlet-Ready Apps with the Service information they need.

It is recommended that Cloudlet-Ready Apps do both things above, so that it can use a cloudlet whether it is started by itself or whether it is started from a Cloudlet Client. 

# Using the Library

To use the Cloudlet Android Library add the following dependency: `edu.cmu.sei.ams.cloudlet:client-lib-android:1.7+`

# Finding Cloudlets Explicitly

The Cloudlet Android Library provides an Android-specific way of performing the location of a Cloudlet via `AsyncTasks`. The use of `AsyncTasks` is required to do any network connectivity on Android.

The main class for a cloudlet-ready app is the `FindCloudletAndStartService` class. This class extends AsyncTask, so it is very easy to use. In addition to the FindCloudletAndStartService class, you will also need to pass in an implementation of the CloudletCallback interface to handle the results the task finds. The other parameters are the name of the service being searched, and the ranking method used to select a Cloudlet if several are available. An example of this is shown below:

    new FindCloudletAndStartService(this, "edu.cmu.sei.ams.face_rec_service_opencv", 
        new CpuBasedRanker(), new CloudletCallback<ServiceVM>()
    {
        @Override
        public void handle(ServiceVM result)
        {
            /**
             * Use the ServiceVM. The result variable with contain both the IP 
             * and port of the required service.
             * Note: The ServiceVM may be null for the following reasons:
             *      1. A cloudlet with the requested service could not be found
             *      2. The service failed to start
             */
        }
    }).execute();

# Allowing Cloudlet-Ready Apps to Start from Cloudlet Client

Cloudlet Client is a standalone program that is able to monitor cloudlets, get information from them, and start cloudlet-ready apps. In order to successfully start an app from the Cloudlet Client, the app has to be configured to handle intents properly.

Cloudlet Client communicates with a cloudlet-ready app by sending an `Intent` with information about the server associated with that app, and letting the Android OS start the cloudlet-ready App that has registered for that particular Intent. From the point of view of the Cloudlet-Ready App, the only modifications required is that it has to be able to handle a particular Intent defined for that app only, and receive information from it.

The following steps are required to enable apps to be started from Cloudlet Client:

## Configuration

The app has to register for an `Intent` with an action specific for the service that it wants to connect to, composed of the Service ID plus the suffix `.CLOUDLET_READY_START`. For example, the Sphinx Speech Recognition Test Client app uses the service with the ID `edu.cmu.sei.ams.speech_rec_service` from its package and therefore contains the action `edu.cmu.sei.ams.speech_rec_service.CLOUDLET_READY_START`. The Service ID is stored inside the Overlay files, so that the Cloudlet Client App knows which intent to launch for each cloudlet-ready app.

Registering for a new intent can be done by adding the following `Intent Filter` to the `Activity` in the app that will be started launched from the Cloudlet Client:

    <intent-filter>
        <action android:name="<service_id>.CLOUDLET_READY_START" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>

For example, for the Sphinx Speech Recognition service the following intent filter should be used:

    <intent-filter>
        <action android:name="edu.cmu.sei.ams.speech_rec_service.CLOUDLET_READY_START" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>

## Handling the Intent

The cloudlet-ready app has to handle the intent that the Cloudlet Client will send it when starting it. When the cloudlet-ready App is started by the Cloudlet Client, the Intent that starts it will contain extra information about where the cloudlet-ready app Ssrver is located; in particular, its IP address and port. These have to be received by the app in order for it to know where to connect to. The library client-lib-android (1.7.0+) provides a class `ServiceConnectionInfo` which can handle this step. This class has the several methods, as described below. The most important one is `loadFromIntent` which gets the IP and port from an intent, if any, and returns true if it succeeded. The simplest way to call it is to pass `getIntent()` as a parameter. The corresponding getters can then return this information. The `storeInto` and `loadFromPreferences` methods can be used, optionally, to store and load this information from the app's preferences store. 

* `getIpAddress, getPortNumber` Returns the IP and port stored in this object, respectively.

* `boolean loadFromIntent(Intent)` Gets the IP and port from an Intent with the structure described above, and stores them inside this object. It will also remove the extras from the intent to avoid reloading information if the user navigates to another Activity and then back to it.

* `storeIntoPreferences(...)` Optional; stores the IP and port into the given preference fields for this app.

* `loadFromPreferences(...)` Optional; loads the IP and port from the given preference fields fro this app.
 
# Example
The following is a simple example of a method `findService` that could be called by a cloudlet-ready app from its `onResume` method on some specific activity to handle both finding cloudlets and managing cloudlet intents.
 
    class SphinxAndroidClientActivity extends Activity {
     
         ....
 
         private ServiceConnectionInfo connectionInfo = new ServiceConnectionInfo();
 
         protected void findService()
         {
             if(this.connectionInfo.loadFromIntent(getIntent()))
             {
                  // If the IP and port are obtained from the intent, store them also into our internal prefs.
                 this.connectionInfo.storeIntoPreferences(this, getString( R.string.pref_ipaddress),
                    getString( R.string.pref_directory));
             }
             else
             {
                 // Code to get cloudlet
                 new FindCloudletAndStartService(this, this.SERVICE_ID, new CpuBasedRanker(), 
                   new CloudletCallback<ServiceVM>() {
                     @Override
                     public void handle(ServiceVM result) {
                         if (result == null) {
                             Toast.makeText(SphinxAndroidClientActivity.this, "Failed to locate a 
                                 cloudlet for this app", Toast.LENGTH_LONG).show();
                             return;
                         }
                         Log.v("SPEECH", "GOT SERVICE RESULT: " + result.getInstanceId());
                         Toast.makeText(SphinxAndroidClientActivity.this, "Located a cloudlet to use!",   
                            Toast.LENGTH_LONG).show();
                         connectionInfo.setIpAddress(result.getAddress().getHostAddress());
                         connectionInfo.setPortNumber(result.getPort());
                         connectionInfo.storeIntoPreferences(SphinxAndroidClientActivity.this,
                            SphinxAndroidClientActivity.this.getString(R.string.pref_ipaddress),
                            SphinxAndroidClientActivity.this.getString(R.string.pref_portnumber));
                     }
                 }).execute();
             }
         }
     }

# Appendix: Tips for building Gradle Apps

Gradle is the recommended method to set up a Cloudlet-Ready app (though not the only one). The following are tips to use Gradle when creating a Cloudlet-Ready App from scratch.
Gradle requires a specific file structure to function correctly, that file structure can be seen below:
<Project Home>
src
main
java (contains java source files)
res (contains resources, such as Android layouts)
AndroidManifest.xml
test
java (contains test source files •res (contains test resources)
 build.gradle
A “build.gradle” file located in the root directory of your project defines your project as a Gradle project. In this file, you import Gradle plugins to add specific tasks and attributes to your project. For example including the Java plugin will allow you to compile Java source files and including the Android plugin will allow you to build an APK (as well as generate the R class, sign the apk, etc).
Notes about the build.gradle files:
Many of the files contain “apply plugin: 'maven'”. This plugin allows for two things: a.First, it allows the use of Maven repositories for resolving dependencies. b.Second, it allows Gradle to publish the compiled artifacts to a Maven repository.
The repositories section lists repositories that can be used for dependency resolving. The order should be mavenLocal, Aurora, mavenCenteral. When resolving, this tells maven to look at your local cache, then Aurora, and then finally Maven’s central repository.
Some of the examples have “task sourcesJar...”, “task javadocJar...”, and then an “artifacts” tag. Normally, Gradle will only compile your code in to a jar, however when these tags are present Gradle is instructed to compile the source files in to their own jar and the javadocs in to their own jar (resulting in 3 total jar files). This is very useful when publishing the jars to a maven repository.
Many of the build.gradle files have the “apply plugin: 'android'. This plugin will auto-include the Java and Maven plugins so you do not have to. The Android plugin allows you to use the android {} tag in your build file to specify a number of Android specific properties, such as the target version.a.To use the android tag, the first tag in the build.gradle file must be a buildscript tag that informs Gradle where to locate the android plugin.
 
