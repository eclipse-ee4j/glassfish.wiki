# About this page
***
_Use this page to discuss proposals for Eclipse GlassFish 8.0 API. The primary goal of this release is to add support for Jakarta EE 11. Support for other features and changes are under discussion._

## Improving and Modernizing the Codebase

* Required support for latest JDKs, dropping obsoleted. JDK17 or 21 as the minimum for GF8, it depends also on JEE11.
* Dropping SecurityManager support (even now it is not good).
* Rewrite JMX support
* Reanalyze and rewrite auditlog
* Fix especially any discovered security issues

## Java Module Support

GlassFish7 has to use several --add-opens to be able to work. If all modules would have proper module-info.java, it should not be necessary and maybe we even could remove the reflection in ClassGenerator. I am not sure, but would be the OSGi useful then?

## Break out projects 

Several implementations of APIs, such as Mojarra and Jersey have always been developed in standalone projects. Others, among which Authentication, Authorization and Transactions have not.

Authorization has recently been extracted from GlassFish into the [Exousia](https://github.com/eclipse-ee4j/exousia) project. In order to promote separation of concern, clear module boundaries, and re-use in others projects, we should do the same for Authentication and Transactions at least.

## MicroProfile

There's some consensus about the need to discuss MicroProfile support, but there are discussions around the details needed. Which existing components to use? How to integrate? Etc.

### Motivation

The connection between MicroProfile and Jakarta EE goes back a long time. A number of the APIs in MicroProfile has originally been [proposed for Java EE 8](https://web.archive.org/web/20210803035139/https://blogs.oracle.com/theaquarium/java-ee-8-community-survey-results-and-next-steps) and were even discussed for the [cloud theme](https://adtmag.com/Blogs/WatersWorks/2011/03/Java-EE7-Vote.aspx) of [Java EE 7](https://jeeconf.com/archive/jeeconf-2012/materials/jee7/).

Currently many Jakarta EE servers also implement MicroProfile, specifically all the most well known and current ones do:

* [WildFly](http://www.mastertheboss.com/eclipse/eclipse-microservices/how-to-build-microprofile-application-on-wildfly/)
* [Open Liberty](https://www.ibm.com/docs/en/was-liberty/base?topic=management-liberty-features)
* [Payara](https://www.payara.fish/solutions/eclipse-microprofile-and-the-payara-platform/)
* [TomEE](https://www.tomitribe.com/blog/tomee-webprofile-vs-tomee-microprofile-vs-tomee-vs-tomee-plume/)

This leaves GlassFish (and its derivatives) as essentially the only well known and current server not to fully implement MicroProfile yet.

### Current situation

GlassFish 7 currently supports (in green) several APIs of the MicroProfile platform:

<img width="570" alt="mp5" src="https://user-images.githubusercontent.com/3037006/206721117-f459a43a-f6c2-4fb6-ad1e-a79c9e8d348e.png">

All the components shown were trivial to add to GlassFish. Specifically MP Config (functions standalone) and MP JWT (builds on top of Jakarta Security) are trivial to add.

**Update:** REST Client added in 7.0.6

### Future situation

Addition of additional components such as Tracing requires more integration, and therefor warrant more discussion. There are several questions.

Do we want to do this at all?
If so, do we develop our own components within the GlassFish project, or do we package existing ones?
If we package existing ones, which ones? SmallRye, Helidon, Payara or Apache?
Do we create a separate distribution that excluded MicroProfile?


## Docker Images

Requested multiple times, but not yet provided are standard docker images for GlassFish. There are multiple questions here, such as which OS to base on, which JDK (variant), and which features we offer beyond just having GF started and available on a port.

**In progress:** https://github.com/docker-library/official-images/pull/14107

## New Admin Console

The current admin console is build using a Faces (JSF) VDL called JSF Template and an associated component set called WoodStock. In the early 2000s those were in use for internal applications in Sun, but haven't seen much usage if any at all outside Sun. Since the early 2000s these have not been updated, and merely dragged along from era to era. It is a technology that was already deemed to be severely outdated mid 2000s.

There is a wish to create the admin console from scratch using "normal" Faces and a modern component set such as PrimeFaces.


