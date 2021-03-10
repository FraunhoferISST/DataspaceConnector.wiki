The communication between the Dataspace Connector and data apps can be achieved by using an integration Framework 
like Apache Camel. This also provides the possibility to use all kinds of different backends for resources registered 
in the connector, as no separate implementation has to be made for each possible protocol. To keep the Dataspace 
Connector lightweight and modular, no integration framework will be integrated directly, but rather be executed 
standalone in parallel to the connector.

This page describes how to use Apache Camel in parallel to the Dataspace Connector and gives examples for connecting 
different backend types.

## Creating Camel application

As there is no existing image for running Camel standalone, a Camel application has to be created. This example uses 
Camel with Springboot and uses the *Spring XML DSL* for making configurations and defining routes. 

At the moment, this example only shows how to define routes at start-up, but not at runtime. An addition on how to 
deploy routes dynamically will follow soon.

The application can be created by following these steps:

### 1. Create project

Create a new *Spring Initializer* project. 

### 2. Add dependencies

Add these dependencies to the project's POM:
	
	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-spring-boot-bom</artifactId>
		<version>3.7.0</version>
		<type>pom</type>
		<scope>import</scope>
	</dependency>

	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-spring-boot-starter</artifactId>
		<version>3.7.0</version>
	</dependency>
	
The Springboot starter contains all dependencies required to run Camel in Spring.	

### 3. Keep Camel Context running

The Camel Context is Camel's runtime system and is thus required for running any routes. Add 
```camel.springboot.main-run-controller=true``` to the project's ```application.properties``` 
(under *src/main/resources*) to keep the Camel Context running for as long as the application is running. Otherwise, it 
will shut down shortly after start-up.

### 4. Define Camel Context

Spring will create a default Camel Context on application start. When using that context, all beans and routes you want 
to use have to be declared separately/in different locations. By defining a Camel Context in an XML file 
(e.g. *camel-context.xml*) and importing that into the Springboot application, the whole context including routes and 
beans can be defined in one place.

The basic structure of the file looks like this:

	<?xml version="1.0" encoding="UTF-8"?>
	<beans xmlns="http://www.springframework.org/schema/beans"
		   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		   xsi:schemaLocation="
		   http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		   http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">

		<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">

		</camelContext>

	</beans>

#### Location of the Camel Context XML file:

1. The XML file can be added directly to the Springboot classpath (in *src/main/resources*) and imported by adding 
```@ImportResource("classpath:camel-context.xml")``` to the application's main class. When using this approach, the 
application will have to be rebuilt every time changes to the Camel Context are made.
2. The XML file can also reside anywhere in the file system (outside the application) and can be imported by adding 
```@ImportResource("file:/some/path/camel-context.xml")``` to the application's main class. With this approach, the 
project just has to be restarted, not rebuilt, when changes to the Camel Context are made. When using this approach, 
the file has to be made available for the application under the specified path, e.g. through a mount when using Docker. 

#### Adding routes:

Inside the *camelContext* tag, any desired number of routes can be added by defining them inside *route* tags:
 
	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route>
			...
		</route>
	</camelContext>

Find more detailed information on how to define routes in the chapter [Defining Camel routes](#defining-camel-routes).

#### Adding beans:

While some routes can run without any additional configuration, others require the declaration of beans. For example, 
a data source bean has to be defined when using a database in a route. All required beans can be defined in the 
*camel-context.xml* file as well and are thus automatically available in the Camel Context. 

**Important:** the *bean* tags have to be declared **outside** the *camelContext* tag:

	<bean id="..." class="..."></bean>

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route>
			...
		</route>
	</camelContext>


## Defining Camel routes

Each Camel route has to contain one start point (*&lt;from uri="..."&gt;*) and at least one endpoint to send a message 
to (*&lt;to uri="..."&gt;*). For these, any Camel component can be used (e.g. *http*, *sql*). Each component used in 
the routes has to be added to the Camel application's POM as a dependency. For this, the component's Springboot starter 
can be used. As all of the routes should either fetch data from or send data to the Dataspace Connector using HTTP, the 
Camel HTTP component should be added in any case:

	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-http-starter</artifactId>
		<version>3.7.0</version>
	</dependency>

Hereinafter, example routes are given for using different Camel components as data sources/sinks.

### Provider

The following examples show how to fetch data from different backend systems and publish it to the Dataspace Connector 
as a resource's data. In all cases, a resource with the specified ID has to be created in the connector first.

#### HTTP

As the Camel HTTP component should already have been added to the POM, no further dependencies are required. Using an 
HTTP backend also does not require any additional beans to be defined. Therefore, only the route definition has to be 
added to *camel-context.xml*. 

The Camel HTTP component cannot be used as a consumer, i.e. that it cannot be used in a *from* tag and thus cannot be 
used as the start of a route. A simple workaround is to use a timer as the route start and then call the HTTP backend.

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route id="http-to-dsc-example">

			<from uri="timer://foo?delay=10000&amp;period=15000"/>

			<setHeader name="CamelHttpMethod"><constant>GET</constant></setHeader>
			<to uri="http://http-demo-backend:8090/demo"/>
			
			<convertBodyTo type="java.lang.String"/>

			<setHeader name="CamelHttpMethod"><constant>PUT</constant></setHeader>
			<setHeader name="Authorization"><constant>Basic YWRtaW46cGFzc3dvcmQ=</constant></setHeader>
			<to uri="http://dataspace-connector:8080/admin/api/resources/3bc8731a-0d82-4899-a3a6-88ab10f31223/data"/>

		</route>
	</camelContext>	
	
This route will start every 15 seconds (with an initial delay of 10 seconds), make an HTTP GET call to the backend and 
send that to the connector as the data of the resource with ID *3bc8731a-0d82-4899-a3a6-88ab10f31223*.

#### SQL 

To use a relational database as the data source, the Camel SQL component has to be added to the POM:

	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-sql-starter</artifactId>
		<version>3.7.0</version>
	</dependency>
	
For Spring to be able to load the database driver for the database connection, the dependency of the chosen database 
management system (e.g. PostgreSQL, MySQL) has to be added to the POM as well.	
	
When using the Camel SQL component, the database to use has to be configured in a bean. Therefore, add a data source 
bean definition to *camel-context.xml*:

	<bean id="testDataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="url" value="jdbc:postgresql://postgres:5432/testdb"/>
		<property name="driverClassName" value="org.postgresql.Driver" />
		<property name="username" value="postgres-user" />
		<property name="password" value="12345"/>
	</bean>

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		
	</camelContext>

Afterwards, the route definition can be added inside the *camelContext* tag. The query to use when fetching data from 
the database has to be specified in the URI of the *from* tag:

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route id="http-to-dsc-example">

			<from uri="sql:select * from test?initialDelay=10000&amp;delay=15000&amp;useIterator=false&amp;dataSource=#testDataSource"/>
			
			<convertBodyTo type="java.lang.String"/>

			<setHeader name="CamelHttpMethod"><constant>PUT</constant></setHeader>
			<setHeader name="Authorization"><constant>Basic YWRtaW46cGFzc3dvcmQ=</constant></setHeader>
			<to uri="http://dataspace-connector:8080/admin/api/resources/3bc8731a-0d82-4899-a3a6-88ab10f31223/data"/>

		</route>
	</camelContext>	

This route will start every 15 seconds (with an initial delay of 10 seconds), fetch data from the database using the 
specified query and send that to the connector as the data of the resource with ID 
*3bc8731a-0d82-4899-a3a6-88ab10f31223*.
	
Note that the data source bean's ID is referenced as the value for the query parameter *dataSource* in the *from* tag. 
This allows you to specify the correct data source if multiple data source beans are defined. There is also a query 
parameter *useIterator* which is set to *false*. This defines that all records returned by the query will be fetched and 
sent in **one** message. If the value is set to *true*, **each** record returned by the query will be sent in a 
**separate** message.

#### MQTT

To use an MQTT broker as the data source, the Camel MQTT component has to be added to the POM. As no Springboot starter 
is available for that component, the Paho component can be used instead. It also offers support for MQTT, but is, as 
opposed to the MQTT component, implemented using the *Eclipse Paho* library. Add the following dependency to the POM:

	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-paho-starter</artifactId>
		<version>3.7.0</version>
	</dependency> 
	
Using the Paho component does not require additional beans to be defined, as all information required for the 
connection can be given in the URI of the *from* tag. Therefore, only the route has to added to *camel-context.xml*:

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route id="http-to-dsc-example">

			<from uri="paho:test-topic?brokerUrl=tcp://mosquitto:1883"/>
			
			<convertBodyTo type="java.lang.String"/>

			<setHeader name="CamelHttpMethod"><constant>PUT</constant></setHeader>
			<setHeader name="Authorization"><constant>Basic YWRtaW46cGFzc3dvcmQ=</constant></setHeader>
			<to uri="http://dataspace-connector:8080/admin/api/resources/3bc8731a-0d82-4899-a3a6-88ab10f31223/data"/>

		</route>
	</camelContext>	

This route will be triggered whenever a new message is published to the topic with name *test-topic* at the MQTT broker 
located at *tcp://mosquitto:1883* and send that message's payload to the connector as the data of the resource with ID
*3bc8731a-0d82-4899-a3a6-88ab10f31223*.		

### Consumer

The following example shows how to fetch a resource's data from the connector and send it to a backend system.

#### File

For Camel to be able to write to a file, the Camel file component has to be added to the POM:

	<dependency>
		<groupId>org.apache.camel.springboot</groupId>
		<artifactId>camel-file-starter</artifactId>
		<version>3.7.0</version>
	</dependency>

No additional beans have to be defined to use the file component, so only the route has to be added to 
*camel-context.xml*. As the route starts with fetching data from the connector using HTTP and the Camel HTTP component 
cannot be used as a consumer, a timer is used as the route start.

	<camelContext id="camelContext" xmlns="http://camel.apache.org/schema/spring">
		<route id="http-to-dsc-example">

			<from uri="timer://foo?delay=10000&amp;period=15000"/>

			<setHeader name="CamelHttpMethod"><constant>POST</constant></setHeader>
			<setHeader name="Authorization"><constant>Basic YWRtaW46cGFzc3dvcmQ=</constant></setHeader>
			<to uri="http://dataspace-connector:8080/admin/api/resources/3bc8731a-0d82-4899-a3a6-88ab10f31223/data"/>
			
			<convertBodyTo type="java.lang.String"/>

			<to uri="file:/output?fileName=resourcedata.txt"/>

		</route>
	</camelContext>	
	
This route will start every 15 seconds (with an initial delay of 10 seconds), fetch the data of the connector's 
resource with ID *3bc8731a-0d82-4899-a3a6-88ab10f31223* and write it to a file located at */output/resourcedata.txt*.	
	
## Using the Dataspace Connector with SSL enabled

In all given example routes the Dataspace Connector is addressed using HTTP, not HTTPS. This is due to the fact that 
in test environments self signed certificates are often used. These lead to an error when Camel tries to call the 
connector. A workaround is either disabling SSL or implementing a custom 
*org.apache.camel.component.http.HttpClientConfigurer* that does not fail with self signed certificates, declare it as 
a [bean](#adding-beans) and add it as a query parameter at the end of the connector URI:

	uri="https://dataspace-connector:8080/...?httpClientConfigurer=#idOfHttpClientConfigurerBean"/>
	
**These workarounds should only be used in test environments. In productive environments SSL should always be enabled 
and real certificates should be used!**	

## Example setup 

To run the newly created Camel application with the Dataspace Connector, the following *docker-compose.yaml* can be 
used (note that this requires a Dockerfile to be added to the Camel application first):

	version: '3'
	services:
	
	  dataspace-connector:
		container_name: dataspace-connector
		build:
		  path/to/DataspaceConnector
		ports:
		  - "8080:8080"
		environment:
		  - SERVER_SSL_ENABLED=false
		  
	  camel:
		container_name: camel
		build:
		  path/to/CamelApplication
		volumes:  
		  - ./path/to/camel-context.xml:/some/path/camel-context.xml

The *camel-context.xml* has to be mounted to the Camel application container under the same path specified in the Camel 
application's main class (*@ImportResource("file:/some/path/camel-context.xml")*). In the *docker-compose.yaml* you can 
also add all services required for the routes, like a database or an MQTT broker.

## Using apps

When using Camel, data apps can be integrated into the routes. There is currently an ongoing discussion on how to 
use data apps in Camel routes and how to transfer usage control relevant information to these apps. An example route
for app usage will be added here as soon as a consensus has been reached.