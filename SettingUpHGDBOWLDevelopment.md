# Setting Up HGDB-OWL Development

The HGDB-OWL module is a full implementation of the `de facto` standard [OWLAPI](http://owlapi.sourceforge.net/) and therefore familiarity with that API is a pre-requisite to taking advantage of the HyperGraphDB based implementation. We will not document what is already documented by the OWLAPI effort. 

If you are not familiar with HyperGraphDB, that is ok. You will just need some basics that you can pick up as you go along.
 
## Maven Setup

The easiest way to start developing with the module is with Maven. Here is a `pom.xml` template that you can use as a starting point:

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.hypergraphdb</groupId>
  <artifactId>owlsample</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <properties>
    <hgdb.version>1.4-SNAPSHOT</hgdb.version>
  </properties>
  
  <dependencies>
    <dependency>
      <groupId>org.hypergraphdb</groupId>
      <artifactId>hgdbowl</artifactId>
      <version>${hgdb.version}</version>        
    </dependency>
    <dependency>
      <groupId>org.hypergraphdb</groupId>
      <artifactId>hgbdbje</artifactId>
      <version>${hgdb.version}</version>
    </dependency>    
  </dependencies>
  
</project>
```

Make sure you put the appropriate HGDB version. Release of HyperGraphDB core and application modules tend to go hand in hand version-wise, which keeps things simpler.

## Non-Maven Setup

If you are not using Maven, or an equivalent dependency management software based on the Maven infrastructure, then you can just add the following necessary jar files to your project:

* For the OWLAPI itself, you'd need: owlapi-api-3.4.2.jar, owlapi-impl-3.4.2.jar,owlapi-apibinding-3.4.2.jar, owlapi-parsers-3.4.2.jar, owlapi-distribution-3.4.2.jar, owlapi-contract-3.4.2.jar, owlapi-tools-3.4.2.jar

* Then, you'd need the HyperGraphDB core and the OWL module:hgdb-${hgdb.version}.jar,hgdbmanagement-${hgdb.version}.jar, hgdbowl-${hgdb.version}.jar
             
* And you have a choice of HyperGraphDB storage, the default one being:hgbdbje-${hgdb.version}.jar,  
je-5.0.34.jar         

* And you if are going to be using the distributed version control, you need:hgdbp2p-${hgdb.version}.jar,mjson-1.4-SNAPSHOT.jar, smack-3.1.0.jar, smackx-3.1.0.jar

But really, using a Maven-based dependency manager would really help.