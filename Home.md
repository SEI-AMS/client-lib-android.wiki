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


