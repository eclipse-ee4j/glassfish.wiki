# Introduction

Watch these links: 
* TCK 11 Project: https://github.com/orgs/jakartaee/projects/12/views/2
* GlassFish TCK Runners repo issue: https://github.com/jakartaee/platform-tck/issues/1434
* TCK CI: https://ci.eclipse.org/jakartaee-platform/job/JakartaEE-TCK/view/EFTL-Certification-Jobs-11/job/11/job/tck/job/eftl-jakartaeetck-run-full/

All TCK tests can be executed directly from the GlassFish git repository (_IN PROGRESS, MANY WILL FAIL_).
Prerequisities are:

* JDK21 or JDK25 with few exceptions
* Docker host(s)
* ```
  mvn clean install -Ptck -pl :tck,glassfish-tck-runner
  ```


Or you can use precreated docker node for these builds: [dmatej/glassfish-jenkins-node](https://hub.docker.com/r/dmatej/glassfish-jenkins-node/tags) for builds on your Jenkins.

In 2024 the TCK team made a huge progress with the [refactoring](https://github.com/jakartaee/platform-tck/tree/tckrefactor) and moving TCK tests to standalone repositories. That means that we have to follow in this repository too. However the "tckrefactor" branch is not compilable as of 16th April 2024 and currently we don't know if tests in it will be yet useful with the release of TCK for Jakarta EE 11 or if everything will be moved to "standalone".

# Parts of the TCK Set

### Activation
* 94 tests, under 1 minute.
```
mvn clean install -Ptck -pl :tck-activation-download,:tck-activation
```

### Application Client
* 27 tests, 2 minutes
```
mvn clean install -Ptck -pl :tck-appclient
```

### Authentication
* 162 tests, 3 minutes.
```
mvn clean install -Ptck -pl :tck-authentication-download,:tck-authentication
```

### Authorization
* 53 tests, 90 seconds
```
mvn clean install -Ptck -pl :tck-authorization-download,:tck-authorization

```

### CDI, Contexts and Dependency Injection
* 1335 tests, 6 minutes.
```
mvn clean install -amd -Ptck -pl :tck-cdi
```

### Concurrency
* 295 tests, 11 minutes.
```
mvn clean install -Ptck -pl :tck-concurrency
```

### Connectors
* 308 (javatest) + 151 (appclient) tests, 9 minutes:
```
mvn clean install -Ptck -pl :tck-connectors -Pjavatest # 308 tests, 81 seconds
mvn clean install -Ptck -pl :tck-connectors -Pappclient # 151 tests, 7,5 minutes
```

### Data
* 99 + 94 tests, 70 seconds
* The tck-data-nosql module has issues with mongo incompatibility with latest docker and linux kernel versions. See comments.
  Mongo 8.2.11 fails 6 tests, later don't start. Use `-Dmongodb.version=latest` where you replace latest with another docker image version.
```
mvn clean install -Ptck -pl :tck-data -amd 
```

### EJB, Enterprise Beans
* This is a huge package, so we usually execute it per partes.
* Tests which wait for timeout for a lot of time, are separated to standalone profiles.
```
# All profiles in this block: 920 tests, 90 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,appclient30 # 254 tests, 50 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,appclient30Stateful # 274 tests, 15 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,appclient30Stateless # 370 tests, 18 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,appclient32 # 22 tests, 2 minutes
```
```
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bb # 586 tests, 65 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbMdb # 91 tests, 33 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbSessionStatefulConcurrency # 40 tests, 19 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbSessionStatefulTimeoutAnnotated # 6 tests, 56 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbSessionStatefulTimeoutDescriptor # 6 tests, 54 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbSessionStateless # 352 tests, 16 minutes
```
```
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteAppException # 292 tests, 50 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteDataSource # 23 tests, 35 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteEnv # 24 tests, 36 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteRest # 1154 tests, 6 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteSingleton # 184 tests, 14 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulConcurrency # 61 tests, 21 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulTimeoutAnnotated # 11 tests, 91 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulTimeoutDescriptor # 11 tests, 92 minutes
```
```
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Misc # 228 tests, 26 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Timer # 178 tests, 51 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Zombie # 1 test, 150 seconds
```
```
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerBasic # 40 tests, 21 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerInterceptor # 60 tests, 8 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerMisc # 64 tests, 6 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleAuto # 36 tests, 17 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleAutoDescriptorExpressionLifecycle # 216 tests, 29 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleExpire # 160 tests, 41 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleTx # 52 tests, 34 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleTxNonPersistent # 52 tests, 34 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32Misc # 24 tests, 2 minutes
```

### EL, Expression Language
* 361 tests, 10 seconds
```
mvn clean install -Ptck -pl :tck-expression-language-download,:tck-expression-language
```

### Faces
```
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pnew # 292 tests, 49 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-maven # 22 tests, 2 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-application-ap # 175 tests, 11 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-application-qz # 70 tests, 11 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-ab # 23 tests, 4 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-html-am #  tests,  minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-html-nz #  tests,  minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-ui-ao #  tests,  minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-ui-pz #  tests,  minutes

mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-ap # 2471 tests, 92 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-component-qz # 1890 tests, 59 minutes


mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-con # 245 tests, 31 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-event # 137 tests, 13 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-fz # 247 tests, 11 minutes
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces -Pold-ant-spec # 161 tests, 15 minutes
```
Or if you need to run just a part of it:
```
# Install our parent, so test poms would not need to download it
mvn clean install -Ptck -pl :tck-faces -Dexec.skip=true 
# Run tests
mvn clean install -Ptck -pl :tck-faces -Pcustom -Dtck.modules=org.eclipse.ee4j.tck.faces.faces22:pom
mvn clean install -Ptck -pl :tck-faces -Pcustom -Dtck.modules=:faceletsTemplate
```

### JDBC
2462 tests, 4 minutes.
Commented out variant with appclient takes more than an hour. As TCK Jenkins runs just the first one, I did the same for now.
```
mvn clean install -Ptck -pl :tck-jdbc
```

### JSON
```
mvn clean install -Ptck -pl :tck-json -amd # 63 seconds
# Or one by one
mvn clean install -Ptck -pl :tck-jsonb # 293 tests
mvn clean install -Ptck -pl :tck-jsonp # 179 tests
mvn clean install -Ptck -pl :tck-jsonp-pluggability # 18 tests
```

### Mail
112 tests, 3 minutes.
```
mvn clean install -Ptck -pl :tck-mail 
```

### Messaging
```
mvn clean install -Ptck -pl :tck-messaging -Pjavatest # 1578 tests, 31 minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,core-a # 63 tests, 6 minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,core-bc # 450 tests,  minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,core-dz # 708 tests,  minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,core20-acrs # 194 tests,  minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,core20-jm # 264 tests,  minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,ee # 187 tests, 16 minutes
mvn clean install -Ptck -pl :tck-messaging -Pappclient,ee20 # 66 tests, 38 minutes
```

### Microprofile
```
mvn clean install -amd -fae -Ptck -pl :tck-microprofile-config # 378 tests, 55 seconds
mvn clean install -amd -fae -Ptck -pl :tck-microprofile-health # 28 tests, 41 seconds
mvn clean install -amd -fae -Ptck -pl :tck-microprofile-jwt # 208 tests, 63 seconds
mvn clean install -amd -fae -Ptck -pl :tck-microprofile-rest-client # 232 tests, 302 seconds
```
### MVC
* 135 tests, 6 minutes
```
mvn clean install -Ptck -pl :tck-mvc
```

### NoSQL
* 112 tests, 76 seconds
```
mvn clean install -Ptck -pl :tck-nosql
```

### Pages
```
mvn clean install -Ptck -pl :tck-pages-download
mvn clean install -Ptck -pl :tck-pages # 682 tests, 50 seconds
mvn clean install -Ptck -pl :tck-pages-platform # 28 tests, 30 seconds
```

### Tags
* 541 tests, 57 seconds
```
mvn clean install -Ptck -pl :tck-tags
```

### Persistence
* 3814 (javatest) + 3 (cdi) tests, 10 minutes
```
mvn clean install -Ptck -pl :tck-persistence -Pcdi # 3 tests, 30 seconds
mvn clean install -Ptck -pl :tck-persistence -Pjavatest # 3814 tests, 10 minutes
```

### REST
* 2796 + 1 tests, 7 minutes.
```
mvn clean install -Ptck -pl :tck-rest,:tck-rest-cdi
```
### Security
* 133 tests, 10 minutes
```
mvn clean install -Ptck -pl :tck-security-download,:tck-security
```

### Servlet
* 1716 tests, 14 minutes.
```
mvn clean install -Ptck -pl :tck-servlet
```

### SOAP Webservices
* 954 tests, 39 minutes
```
mvn clean install -Ptck -pl :tck-soap-download,:tck-soap
```

### Transactions
```
mvn clean install -Ptck -pl :tck-transactions -Pfull,appclient # 29 tests, 2 minutes
mvn clean install -Ptck -pl :tck-transactions -Pfull,javatest # 193 tests, 2 minutes
```

### Validation
* 1049 tests, 3 minutes.
```
mvn clean install -amd -Ptck -pl :tck-validation
```

### WebSocket
* FIXME: Maven Central contains websocket-tck-spec-tests 2.2.0 without several resource files missing. Zip from Eclipse downloads is ok.
* 737 tests, 3 minutes.
```
mvn clean install -Ptck -pl :tck-websocket-download,:tck-websocket
```
