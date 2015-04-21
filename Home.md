# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client/wiki) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android/wiki) (Library for Cloudlet-Ready Apps)
- [client-lib](https://github.com/SEI-AMS/client-lib/wiki) (Java REST Client Library)
- [android-logger](https://github.com/SEI-AMS/android-logger/wiki) ([SLF4J](http://slf4j.org/) Logger for Android)
- [speech-server](https://github.com/SEI-AMS/speech-server/wiki) (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- [speech-android](https://github.com/SEI-AMS/speech-android/wiki) (Test client: Speech Recognition Client)

# client-lib-android (Cloudlet Android Library)

A Cloudlet-Ready app is an application that is able to use a service running on a Cloudlet. To the app, this service is composed mainly of an IP adresss and port on which a server for the app is listening. A cloudlet-ready app uses the Cloudlet Android Library (client-lib-android) to explicitly look for a service on a nearby Cloudlet, and get an IP and port to connect to.

To use the Cloudlet Android Library add the dependency `edu.cmu.sei.ams.cloudlet:client-lib-android:1.7+`

# Finding Cloudlets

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

# Example
The following is a simple example of a method `findService` that could be called by a cloudlet-ready app from its `onResume` method on some specific activity to handle both finding cloudlets and managing cloudlet intents.
 
    class SphinxAndroidClientActivity extends Activity {
     
         ....
 
         private ServiceConnectionInfo connectionInfo = new ServiceConnectionInfo();
 
         protected void findService()
         {
             if(this.connectionInfo.loadFromIntent(getIntent()))
             {
                  // If the IP and port are obtained from the intent, store them 
                  // also into our internal prefs.
                 this.connectionInfo.storeIntoPreferences(this, 
                    getString(R.string.pref_ipaddress),
                    getString( R.string.pref_directory));
             }
             else
             {
                 // Code to get cloudlet
                 new FindCloudletAndStartService(this, this.SERVICE_ID, 
                   new CpuBasedRanker(), 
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

# Tips for building Gradle Apps

[Gradle](https://gradle.org/) is our recommended method to set up a cloudlet-ready app. Here are some tips to use Gradle when creating a cloudlet-ready app.

Gradle requires a specific file structure to function correctly:

    <Project Home>
        src
            main
                java (contains java source files)
                res (contains resources, such as Android layouts)
                AndroidManifest.xml
        test
            java (contains test source files
            res (contains test resources)
        build.gradle

A `build.gradle` file located in the root directory of your project defines your project as a Gradle project. In this file, you import Gradle plugins to add specific tasks and attributes to your project. For example including the Java plugin will allow you to compile Java source files and including the Android plugin will allow you to build an APK (as well as generate the R class, sign the apk, etc).

Notes about the build.gradle files:

1. Many of the files contain `apply plugin: 'maven'`. This plugin enables two things
    * It allows the use of Maven repositories for resolving dependencies.
    * It allows Gradle to publish the compiled artifacts to a Maven repository.

2. The repositories section lists repositories that can be used for dependency resolving. The order should be `mavenLocal`, `Aurora`, `mavenCentral`. When resolving, this tells maven to look at your local cache, then Aurora, and then finally Maven’s central repository.

3. Some of the examples have `task sourcesJar...`, `task javadocJar...`, and then an `artifacts` tag. Normally, Gradle will only compile your code into a jar file. However, when these tags are present Gradle is instructed to compile the source files in to their own jar file and the javadocs in to their own jar filr (resulting in a total of 3 jar files). This is very useful when publishing the jar files to a maven repository.

4. Many of the build.gradle files have `apply plugin: 'android'`. This plugin will auto-include the Java and Maven plugins so you do not have to. The Android plugin allows you to use the `android {}` tag in your build file to specify a number of Android specific properties, such as the target version. Note that to use the android tag, the first tag in the build.gradle file must be a `buildscript` tag that informs Gradle where to locate the android plugin.
 
