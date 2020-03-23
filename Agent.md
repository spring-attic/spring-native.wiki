## Using the GraalVM agent

The GraalVM agent can be attached to an application and during the course of the applications execution it will produce the necessary configuration files for a subsequent native-image build. As the application runs it will observe the types being reflectively accessed, the resources being loaded, the proxies being requested, and it will capture this information in .json files.

This page will walkthrough using the agent to compute the configuration data and then building a native-image using it. A real application will be used to show the process but the same techniques should apply to any application.

*Note: currently there are agent bugs and we'll cover those as we go, how they manifest and how to do deal with them*

### Download and install GraalVM

Although the native-image build is going to be invoked via maven, the agent is shipped with GraalVM and we need to install it. Grab the 20.0.0 release of GraalVM from [here](https://github.com/graalvm/graalvm-ce-builds/releases) - notice there are Java8 and Java11 versions available. Although either should work we have had more issues with the Java11 one, so playing it safe would be selecting the Java8 version.

Install it and set `JAVA_HOME` and `PATH` to point at the home directory within. For example:

```
export JAVA_HOME=/Users/me/installs/graalvm-ce-java8-20.0.0/Contents/Home
export PATH=$JAVA_HOME/bin:$PATH
```

Finally run this command to install the extra native-image bits and pieces into that JDK (including the agent):

```
gu install native-image
```

### Setup the sample project

Like the instructions for using the feature, here we will use the getting started rest service guide. This is the sample project we will be tracing with the agent and then building into a native-image.

```
git clone https://github.com/spring-guides/gs-rest-service
cd gs-rest-service/complete
```


### Update the `pom.xml`

// TODO will need to add repositories if not pulling in version locally mvn installed

#### ensure the project is using a recent version of boot

The agent isn't perfect currently and still seems to miss some things (we are working with the GraalVM team to ensure it gets fixed up). In very recent versions of Spring Boot some reflective loads were refactored into something the agent is able to find. For this reason, try to upgrade your project to Spring Boot 2.3.0.M2. If that is not possible, you may be able to try the agent from a recent dev build of Graal with the experimental flag documented [in this github comment](https://github.com/oracle/graal/issues/1940#issuecomment-583410407) - this bug was to address the problem of the agent not catching all kinds of reflective class loading.

In our case here the project will be simply be updated to 2.3.0.M2.

#### add the maven plugin

GraalVM provides a [maven plugin](https://www.graalvm.org/docs/reference-manual/native-image/#integration-with-maven) that we are going to bring in here. Paste this XML into the pom - we will use it later to invoke the native image build.

```
<profiles>
  <profile>
    <id>graal</id>
    <build>
      <plugins>
        <plugin>
          <groupId>org.graalvm.nativeimage</groupId>
          <artifactId>native-image-maven-plugin</artifactId>
          <version>20.0.0</version>
          <configuration>
            <buildArgs>-Dmode=initialization-only --no-fallback --allow-incomplete-classpath --report-unsupported-elements-at-runtime -H:+ReportExceptionStackTraces --no-server</buildArgs>
          </configuration>
          <executions>
            <execution>
              <goals>
                <goal>native-image</goal>
              </goals>
              <phase>package</phase>
            </execution>
          </executions>
        </plugin>
        <plugin>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
      </plugins>
    </build>
  </profile>
</profiles>
```

The important part is perhaps the `<buildArgs>..</buildArgs>` block showing the options we are passing to the native-image operation and the spring-graal-native feature. Those prefixed `-D` are aimed at the feature.

*Note: see the `--no-server` option. Like a gradle daemon the server here is supposed to help accelerate subsequent builds. Unfortunately there is an [issue](https://github.com/oracle/graal/issues/1952) where the server causes different results to come out of the compilation, hence it is turned off here - in particular we have seen logging disappearing if using the server to aid compilation*

#### add the feature and appropriate configuration dependencies

```
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-context-indexer</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.experimental</groupId>
    <artifactId>spring-graal-native-feature</artifactId>
    <version>0.6.0.BUILD-SNAPSHOT</version>
</dependency>
```

- The `spring-context-indexer` has been in Spring for a while. In a native-image all notion of classpath is lost so it is not possible to explore the classpath to find components at runtime. The indexer actually produces a list of components at Java compile time and captures it in a `spring.components` file in the built application. If Spring starts and finds this file, it uses it instead of attempting to explore the classpath. The indexer can be used for this whether building a native image or just running your application as a standard Java app.

- Why do we need `spring-graal-native-feature`?  This will be discussed in more detail below but basically the feature is being used in a lightweight mode here where it is not providing all the configuration, it is only providing the initialization configuration. That is because the agent does not compute this information.

#### Set the start-class

The native image build needs to know the entry point to your application. It does consult a few places to find it but in our sample we should set it in the properties section of the pom.xml

```
<start-class>com.example.restservice.RestServiceApplication</start-class>
```

#### Update the source code

In the case of this sample, there are no changes to be made but in some Boot applications it may be necessary to make some tweaks to ensure they aren't doing anything that is not supported by GraalVM native images.

##### Proxies

The only kind of proxy allowed with native images is a JDK proxy. It is not possible to use CGLIB or some other kind of generated proxy. In Boot 2.2 the option was added to avoid creating these kinds of native-image incompatible proxies for configuration class contents and this happens to suit native-image compilation. The enhancement in question is discussed [here](https://github.com/spring-projects/spring-framework/wiki/What's-New-in-Spring-Framework-5.x#core-container) and basically applications need to switch to using `proxyBeanMethods=false` in their configuration annotations - the framework code has already all moved to this model.  Here is an example from the webflux-netty sample:

```
@SpringBootApplication(proxyBeanMethods = false)
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

	@RestController
	class Foo {

		@GetMapping("/")
		public String greet() {
			return "hi!";
		}
	}

}
```



### Create a location for the generated configuration

This can be anywhere but that location needs to be under a location of `META-INF/native-image` and on the classpath so that the native image operation will automatically pick it up. If we want to keep this config around we can generate it straight into the project and perhaps store it in version control:
```
mkdir -p src/main/resources/META-INF/native-image
```

*Note: the 'proper' location is perhaps a \<groupid>/\<artifactid> location below native-image but just keeping it simple here for now*

### Run the app with the agent

```
mvn clean package
java -jar -agentlib:native-image-agent=config-output-dir=src/main/resources/META-INF/native-image \
  -jar target/rest-service-0.0.1-SNAPSHOT.jar
```

It will run as normal. **IMPORTANT** Whilst it is up make sure you exercise any codepaths you want to ensure are covered by the native image that will be built. Exercising those paths may cause extra reflection access or resource loading, etc.

Shutdown the app.

Notice the files that now exist in the folder:

```
ls -l src/main/resources/META-INF/native-image
total 256
-rw-r--r--  1 foo  bar      4 18 Mar 18:59 jni-config.json
-rw-r--r--  1 foo  bar   1057 18 Mar 18:59 proxy-config.json
-rw-r--r--  1 foo  bar  98309 18 Mar 18:59 reflect-config.json
-rw-r--r--  1 foo  bar  17830 18 Mar 18:59 resource-config.json
```

### What about initialization configuration?

What the agent doesn't compute is which types need build time vs run time initialization. For this reason the spring-graal-native feature is still going to be used, but *only* to provide that initialization information. All the reflection/resource/proxy configuration is going to be what we generated.

*Note: The feature is also providing a couple of substitutions - these are kind of 'patches' for classes in the framework or dependant libraries that don't properly support native-image. These should be temporary and the proper solution pushed back into the framework/library concerned. You might have to develop substitutions of your own if your dependant libraries are slow to fix themselves for GraalVM native-image interop*

### Build the app!

```
mvn -Pgraal clean package
```

Did it build cleanly? If so the resultant executable will be in the `target` folder named after the `start-class` (in this case `com.example.restservice.RestServiceApplication`).

Did it fail? See the [troubleshooting](wiki/Troubleshooting) page. As of writing this step works.

### Run it

````
./target/com.example.restservice.RestServiceApplication
````

Nooooo! It failed. This is a realistic situation right now - you have to work a little harder whilst the agent is missing things. Let's do that now and troubleshoot this problem.

When launching it:

```
Caused by: java.util.MissingResourceException:
  Resource bundle not found javax.servlet.http.LocalStrings. 
  Register the resource bundle using the option 
    -H:IncludeResourceBundles=javax.servlet.http.LocalStrings.
```

Let's tweak pom.xml and add `-H:IncludeResourceBundles=javax.servlet.http.LocalStrings` to the `<buildArgs>` section as another option.

Recompile, now it fails with:

```
Caused by: java.util.MissingResourceException:
  Resource bundle not found javax.servlet.LocalStrings. 
  Register the resource bundle using the option 
    -H:IncludeResourceBundles=javax.servlet.LocalStrings
```

Let's add that `-H:IncludeResourceBundles=javax.servlet.LocalStrings` to pom.xml `<buildArgs>`, and recompile again.

Now it might launch but on curling to the endpoint `curl http://localhost:8080/greeting` it will show:

```
Caused by: java.lang.ClassNotFoundException: 
  org.apache.catalina.authenticator.jaspic.AuthConfigFactoryImpl
	at com.oracle.svm.core.hub.ClassForNameSupport.forName(ClassForNameSupport.java:60) ~[na:na]
```

This is what happens when the agent misses a reflective usage. This particular one is [issue 2198](https://github.com/oracle/graal/issues/2198) - it has been fixed but after Graal 20.0.  In this situation we can manually add this entry, open up `src/main/resources/META-INF/native-image/reflect-config.json` and insert this on line 2 (after the `[` on line 1):

```
{
 "name":"org.apache.catalina.authenticator.jaspic.AuthConfigFactoryImpl",
 "allDeclaredConstructors":true,
 "allDeclaredMethods":true
},
```

Recompile it and re-run, it works!

```
Mar 19, 2020 7:50:17 PM org.springframework.boot.web.embedded.tomcat.TomcatWebServer start
INFO: Tomcat started on port(s): 8080 (http) with context path ''
Mar 19, 2020 7:50:17 PM org.springframework.boot.StartupInfoLogger logStarted
INFO: Started RestServiceApplication in 0.097 seconds (JVM running for 0.101)
```

See the startup time is <100ms, compared ~1500ms when starting the fat jar.

### Phew

Hopefully that has given you a taste of the process of building native images. There is much more coming down the pipeline in Spring to optimize in all areas - smaller images, reduced memory usage, faster native image compilation. We are also working with Graal team in all the pitfall areas shown above - things across the board should only get better. If applying these techniques to your own application and having problems, see the page covering [troubleshooting](wiki/Troubleshooting).
