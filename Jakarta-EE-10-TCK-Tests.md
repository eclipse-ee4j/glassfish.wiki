# Introduction

All TCK tests can be executed directly from the GlassFish git repository. Prerequisities are:

* JDK17
* Maven 3.9.6+
* Ant 1.10.14+
* Docker host(s)

Or you can use precreated docker node for these builds: [dmatej/glassfish-jenkins-node](https://hub.docker.com/r/dmatej/glassfish-jenkins-node/tags) for builds on your Jenkins.

In 2022 we were able to run all TCK tests on private computers in addition to the Eclipse TCK project ([Platform TCK Builds](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/10.0.x/) and [Standalone TCK Builds](https://ci.eclipse.org/jakartaee-tck/view/EFTL-Certification-Jobs-10/job/eftl-jakartaeetck-run-standalone/)). Results with some really short info are [here (Google Docs table)](https://docs.google.com/spreadsheets/d/18BARERS-smPDv6vfK-73k5Gy3OrA2mUvBamwL7iGA3Q/edit#gid=0).

Since then we made some changes, so now we are not using a bash script any more, but all TCK tests were integrated to the GlassFish build.

### Application Client

* 50 tests, build takes around 6 minutes.
 
```
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=ApplicationClientITest
```