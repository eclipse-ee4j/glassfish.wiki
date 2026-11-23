# Introduction

🔥🔥🔥 WARNING: This file is actually updated until I remove this message. 🔥🔥🔥

Watch these links: 
* TCK 11 Project: https://github.com/orgs/jakartaee/projects/12/views/2
* GlassFish TCK Runners repo issue: https://github.com/jakartaee/platform-tck/issues/1434
* ...?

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
🔥 TODO: Still JEE10 Platform based, fails to start the server.
 
```
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=ApplicationClientITest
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
# 90 minutes, 903 tests, 1 error, 18 skipped, FIXME
# Overlaps with other tests
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,appclient
# [ERROR]   ClientTest.initializationError » Deployment Could not deploy ejb3_bb_stateless_enventry.ear as ejb3_bb_stateless_enventry

# 3 hours, 1012 tests, 1 error
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bb
# [ERROR]   ClientTest.initializationError » Deployment Could not deploy ejb3_bb_stateless_enventry.ear as ejb3_bb_stateless_enventry

# 26 tests, 13 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbEjbLiteConcurrencyTimeout

# 6 tests, 54 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbEjbLiteJspTimeoutAnnotated

# 6 tests, 54 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30bbEjbLiteJspTimeoutDescriptor

# 292 tests, 50 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteAppException

# 23 tests, 35 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteDataSource

# 24 tests, 36 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteEnv

# 1154 tests, 6 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteRest

# 184 tests, 14 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteSingleton

# 61 tests, 21 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulConcurrency

# 11 tests, 91 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulTimeoutAnnotated

# 11 tests, 92 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30LiteStatefulTimeoutDescriptor

# 228 tests, 26 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Misc

# 178 tests, 51 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Timer

# 1 test, 150 seconds
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb30Zombie

# 40 tests, 21 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerBasic

# 60 tests, 8 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerInterceptor

# 64 tests, 6 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerMisc

# 36 tests, 17 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleAuto

# 216 tests, 29 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleAutoDescriptorExpressionLifecycle

# 160 tests, 41 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleExpire

# 52 tests, 34 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleTx

# 52 tests, 34 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32LiteTimerScheduleTxNonPersistent

# 24 tests, 2 minutes
mvn clean install -Ptck -pl :tck-enterprise-beans -Pfull,ejb32Misc
```

### EL, Expression Language
* 361 tests, 10 seconds
```
mvn clean install -Ptck -pl :tck-expression-language-download,:tck-expression-language
```

### Faces
* ? tests, need 150 minutes.
* See https://github.com/jakartaee/faces/pull/2279 - tck breaks locally for now, it seems it is caused by some dependency update, I expect it will start breaking Jenkins later too, so this PR is required to be merged and released in TCK 4.1.3. 
```
mvn clean install -Ptck -pl :tck-faces-download,:tck-faces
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
mvn clean install -Ptck -pl :tck-messaging-jms # 903 tests, 2 failures, 20 minutes
[ERROR] Errors: 
[ERROR]   TxTopicTestsIT.transactionRollbackOnSessionCloseReceiveTopicTest:418  transactionRollbackOnSessionCloseReceiveTopicTest
[ERROR]   TxTopicTestsIT.txRollbackOnConnectionCloseReceiveTopicTest:678  txRollbackOnConnectionCloseReceiveTopicTest

mvn clean install -Ptck -pl :tck-messaging-jms-platform -Pjavatest # 1578 tests, 31 minutes
mvn clean install -Ptck -pl :tck-messaging-jms-platform -Pappclient,core # 1221 tests, 58 minutes
mvn clean install -Ptck -pl :tck-messaging-jms-platform -Pappclient,core20 # 458 tests, 48 minutes
mvn clean install -Ptck -pl :tck-messaging-jms-platform -Pappclient,ee # 187 tests, 16 minutes
mvn clean install -Ptck -pl :tck-messaging-jms-platform -Pappclient,ee20 # 66 tests, 38 minutes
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

```
mvn clean install -Ptck -pl :tck-persistence-platform # 3814 (javatest) + 3 (cdi) tests, 10 minutes


mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#appManaged # 1749 tests, 5-6 hours.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#appManagedNoTx # 1887 tests, 5-6 hours.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#pmServlet # 1895 tests, 96 minutes.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#puServlet # 1885 tests, 2 hours.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#stateful3 # 1749 tests, 2-3 hours.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=PersistenceITest#stateless3 # 1897 tests, 160 minutes.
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

🔥 TODO: Still based on JEE10 Platform.

```
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=WebservicesITest#webservices12 # 242 tests, 96 minutes.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=WebservicesITest#webservices13 # 53 tests, 27 minutes.
```

### Transactions

🔥 TODO: Still based on JEE10 Platform

```
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=TransactionsITest#jta # 141 tests, 17 minutes.
mvn clean install -Ptck -pl :platform-tck-runner -Dit.test=TransactionsITest#xa # 66 tests, 10 minutes.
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
