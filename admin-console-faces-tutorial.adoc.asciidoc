= Creating JSF Pages in GlassFish Admin Console
:toc:
:toclevels: 3
:sectnums:

== Introduction

This tutorial demonstrates how to create a new Jakarta Faces (JSF) page in the GlassFish Admin Console and integrate it into the sidebar navigation. The example creates a "Hello World" page that displays a message retrieved from a CDI bean.

== Prerequisites

* GlassFish 7.x source code
* Maven 3.9.0+
* JDK 17+
* Basic knowledge of Jakarta Faces and CDI

== Overview

The GlassFish Admin Console supports two types of pages:

1. **JSF-templating pages** (`.jsf` files) - Legacy templating system
2. **Jakarta Faces pages** (`.xhtml` files) - Modern JSF pages (NEW)

This tutorial focuses on creating modern Jakarta Faces pages that can be integrated into the existing console.

== Step-by-Step Implementation

=== Step 1: Create the Plugin Module Structure

Create a new Maven module for your console plugin:

[source,bash]
----
mkdir -p appserver/admingui/hello-world/src/main/java/org/glassfish/helloworld/admingui
mkdir -p appserver/admingui/hello-world/src/main/resources/META-INF/{admingui,resources/helloworld}
----

=== Step 2: Create the Maven POM

Create `appserver/admingui/hello-world/pom.xml`:

[source,xml]
----
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.glassfish.main.admingui</groupId>
        <artifactId>admingui</artifactId>
        <version>7.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>console-hello-world-plugin</artifactId>
    <packaging>glassfish-jar</packaging>

    <name>Admin Console Hello World Plugin</name>
    <description>Hello World plugin example for GlassFish Admin Console</description>

    <dependencies>
        <dependency>
            <groupId>jakarta.enterprise</groupId>
            <artifactId>jakarta.enterprise.cdi-api</artifactId>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.glassfish.main.admingui</groupId>
            <artifactId>console-common</artifactId>
            <version>${project.version}</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
----

=== Step 3: Create the CDI Bean

Create `src/main/java/org/glassfish/helloworld/admingui/HelloWorldBean.java`:

[source,java]
----
package org.glassfish.helloworld.admingui;

import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Named;

@Named
@RequestScoped
public class HelloWorldBean {

    public String getMessage() {
        return "Hello World from GlassFish Admin Console!";
    }

    public String getDescription() {
        return "This is a JSF page created using Jakarta Faces in the GlassFish Admin Console.";
    }
}
----

=== Step 4: Create the Console Plugin Service

Create `src/main/java/org/glassfish/helloworld/admingui/HelloWorldConsolePlugin.java`:

[source,java]
----
package org.glassfish.helloworld.admingui;

import java.net.URL;
import org.glassfish.api.admingui.ConsoleProvider;
import org.jvnet.hk2.annotations.Service;

@Service
public class HelloWorldConsolePlugin implements ConsoleProvider {

    @Override
    public URL getConfiguration() {
        return null; // Uses default META-INF/admingui/console-config.xml
    }
}
----

=== Step 5: Configure the Console Integration

Create `src/main/resources/META-INF/admingui/console-config.xml`:

[source,xml]
----
<?xml version="1.0" encoding="UTF-8"?>
<console-config id="helloworld">

    <integration-point
        id="helloworld_nav_node"
        type="org.glassfish.admingui:navNode"
        priority="100"
        parentId="tree"
        content="navigation/helloWorldNavNode.jsf"
    />

</console-config>
----

**Key Configuration Elements:**

* `type="org.glassfish.admingui:navNode"` - Adds a navigation node to the sidebar
* `priority="100"` - Controls the order in the navigation (lower = higher in the list)
* `parentId="tree"` - Adds to the main navigation tree
* `content` - Points to the JSF template that defines the navigation node

=== Step 6: Create the Navigation Node Template

Create `src/main/resources/META-INF/resources/helloworld/navigation/helloWorldNavNode.jsf`:

[source,xml]
----
<sun:treeNode id="helloWorldNode"
    text="Hello World"
    url="/helloworld/hello.xhtml"
    imageURL="/resource/images/instance.gif"
    target="main"
/>
----

**Template Attributes:**

* `text` - Display name in the sidebar
* `url` - Target JSF page (`.xhtml` extension for Jakarta Faces)
* `imageURL` - Icon displayed next to the navigation item
* `target="main"` - Opens in the main content area

=== Step 7: Create the JSF Page

Create `src/main/resources/META-INF/resources/helloworld/hello.xhtml`:

[source,xhtml]
----
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" 
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:h="jakarta.faces.html"
      xmlns:f="jakarta.faces.core">
    <h:head>
        <title>Hello World - GlassFish Admin Console</title>
        <!-- Include GlassFish Admin Console CSS -->
        <link rel="stylesheet" type="text/css" 
              href="#{request.contextPath}/theme/com/sun/webui/jsf/suntheme/css/css_master.css"/>
        <link rel="stylesheet" type="text/css" 
              href="#{request.contextPath}/resource/common/css/style.css"/>
        <style type="text/css">
            .hello-container {
                padding: 20px;
                margin: 20px;
                background-color: #f8f9fa;
                border: 1px solid #dee2e6;
                border-radius: 5px;
            }
            .hello-title {
                color: #2c5aa0;
                font-size: 24px;
                font-weight: bold;
                margin-bottom: 15px;
            }
        </style>
    </h:head>
    <h:body>
        <div class="hello-container">
            <div class="hello-title">
                <h:outputText value="GlassFish Admin Console JSF Example"/>
            </div>
            <div>
                <h:outputText value="#{helloWorldBean.message}"/>
            </div>
            <div>
                <h:outputText value="#{helloWorldBean.description}"/>
            </div>
            <br/>
            <h:form>
                <h:commandButton value="Refresh Page" 
                                action="#{null}" 
                                styleClass="Btn1"/>
            </h:form>
        </div>
    </h:body>
</html>
----

**Key JSF Features:**

* Standard Jakarta Faces XHTML template
* CDI bean access via `#{helloWorldBean.message}`
* GlassFish console CSS integration
* JSF form components (`h:form`, `h:commandButton`)

=== Step 8: Update Build Configuration

Add the new module to `appserver/admingui/pom.xml`:

[source,xml]
----
<modules>
    <!-- existing modules -->
    <module>commandrecorder</module>
    <module>hello-world</module>  <!-- ADD THIS LINE -->
    <module>community-theme</module>
    <!-- remaining modules -->
</modules>
----

Add the plugin dependency to `appserver/admingui/war/pom.xml`:

[source,xml]
----
<dependency>
    <groupId>${project.groupId}</groupId>
    <artifactId>console-hello-world-plugin</artifactId>
    <version>${project.version}</version>
    <exclusions>
        <exclusion>
            <groupId>*</groupId>
            <artifactId>*</artifactId>
        </exclusion>
    </exclusions>
</dependency>
----

=== Step 9: Build and Test

Build GlassFish with the new plugin:

[source,bash]
----
mvn clean install -Pfast
----

Start GlassFish and access the Admin Console:

[source,bash]
----
./appserver/distributions/glassfish/target/stage/glassfish7/bin/asadmin start-domain
----

Navigate to http://localhost:4848 and look for "Hello World" in the sidebar navigation.

== Architecture Overview

=== How It Works

1. **Plugin Discovery**: The `HelloWorldConsolePlugin` service is discovered by HK2
2. **Configuration Loading**: The `console-config.xml` is loaded and parsed
3. **Integration Points**: Navigation nodes are registered with the console framework
4. **Resource Loading**: JSF pages and resources are loaded from `META-INF/resources/`
5. **CDI Integration**: Beans are available in JSF pages via standard EL expressions

=== File Structure

----
hello-world/
├── pom.xml
├── src/main/java/
│   └── org/glassfish/helloworld/admingui/
│       ├── HelloWorldBean.java           # CDI Bean
│       └── HelloWorldConsolePlugin.java  # HK2 Service
└── src/main/resources/
    └── META-INF/
        ├── admingui/
        │   └── console-config.xml         # Plugin Configuration
        └── resources/helloworld/
            ├── hello.xhtml                # Main JSF Page
            └── navigation/
                └── helloWorldNavNode.jsf  # Navigation Template
----

=== Integration Points

The GlassFish Admin Console supports various integration points:

* `org.glassfish.admingui:navNode` - Navigation sidebar items
* `org.glassfish.admingui:mastheadStatusArea` - Header status area
* `org.glassfish.admingui:configuration` - Configuration sections

== Advanced Features

=== Accessing GlassFish Services

You can inject GlassFish services into your CDI beans using HK2 producers:

[source,java]
----
@ApplicationScoped
public class ServiceProducer {
    
    @Produces
    CommandRunner getCommandRunner() {
        return Globals.getDefaultHabitat().getService(CommandRunner.class);
    }
}
----

=== Security Integration

Access user information via Jakarta Security:

[source,java]
----
@Inject
SecurityContext securityContext;

public String getCurrentUser() {
    return securityContext.getCallerPrincipal().getName();
}
----

=== Styling

Use existing GlassFish CSS classes:

* `.Btn1` - Primary button style
* `.TblCol_sun4` - Table column style
* `.mastheadButton_4_sun4` - Masthead button style

== Troubleshooting

=== Common Issues

1. **Page not found**: Ensure the URL in the navigation node matches the XHTML file location
2. **CDI bean not found**: Verify the bean is `@Named` and in the correct package
3. **Navigation not appearing**: Check the console-config.xml syntax and integration point type
4. **CSS not loading**: Verify the CSS paths in the XHTML head section

=== Debugging

Enable debug logging to see plugin loading:

[source,bash]
----
asadmin set-log-levels org.glassfish.admingui=FINE
----

== Conclusion

This tutorial demonstrated how to create a modern Jakarta Faces page integrated into the GlassFish Admin Console. The approach provides:

* **Modern JSF Development** - Use standard Jakarta Faces instead of legacy templating
* **CDI Integration** - Full dependency injection support
* **Modular Architecture** - Plugin-based approach for maintainability
* **Console Integration** - Seamless integration with existing navigation and styling

The example can be extended to create complex administrative interfaces while maintaining consistency with the existing GlassFish Admin Console design and functionality.
