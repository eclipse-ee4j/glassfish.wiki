# Eclipse GlassFish Wiki

This wiki is for information related mostly to the development of Eclipse GlassFish.

# How to Use Eclipse GlassFish

* Download Eclipse GlassFish: 
  * [Download Page](https://download.eclipse.org/ee4j/glassfish/)
  * [Maven Central](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/)
  * [Jakarta Staging](https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/)
* Read [Eclipse GlassFish Documentation](https://glassfish.org/documentation.html)
* Use [Eclipse GlassFish Docker Container](https://github.com/eclipse-ee4j/glassfish.docker/wiki)
* Browse Eclipse GlassFish own tests
  * They don't use the docker image, however these tests use similar principles.
  * These tests use `glassfish-itest-tools` instead of docker.
  * [Eclipse GlassFish Application Tests](https://github.com/eclipse-ee4j/glassfish/tree/master/appserver/tests/application/src/test/java/org/glassfish/main/test/app) are covering application compatibility with GlassFish.
  * [Eclipse GlassFish Admin Tests](https://github.com/eclipse-ee4j/glassfish/tree/master/appserver/tests/admin/tests/src/test/java/org/glassfish/main/admin/test) are covering usage of `asadmin` and the REST Admin Interface.
* Browse Jakarta EE resources
  * [Jakarta EE Learn](https://jakarta.ee/learn/)
  * [Jakarta EE Tutorial](https://jakartaee.github.io/jakartaee-documentation/jakartaee-tutorial/current/)
  * [Jakarta EE Examples](https://github.com/eclipse-ee4j/jakartaee-examples)

# How to Develop Eclipse GlassFish

* Short howto for GlassFish developers: https://github.com/eclipse-ee4j/glassfish?tab=readme-ov-file#eclipse-glassfish
* [Tutorial to create Admin Console plugins with Jakarta Faces](admin-console-faces-tutorial.adoc)
* [TCK Tests](https://github.com/eclipse-ee4j/glassfish/wiki/TCK-Tests)
