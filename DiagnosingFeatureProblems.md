## Diagnosing issues with the feature

Sometimes you want to use the feature but can't - maybe you like that the feature does offer that more optimal mode of discarding unecessary configuration at image build time which the agent mode doesn't. When using the feature you either get an error about some missing piece of configuration, or worse you get no error and it doesn't work (implying there is probably missing configuration but it isn't critical for the app to start, it is just critical for it to actually work!).  If the error is clear then you can follow the guidlines in the [extension guide](ExtensionGuide.md) and perhaps contribute it back. But in the case where you have no idea, what do you do?

The first step to take here is try and run it with the agent.

```
mkdir -p native-image-config
mvn clean package
java -agentlib:native-image-agent=config-output-dir=native-image-config \
  -jar target/myapp-0.0.1-SNAPSHOT.jar
```


After hitting the app via whatever endpoints you want to be exercised and shutting it down, there will be config files in the output folder:

```
ls -l native-image-config
-rw-r--r--  1 foo bar    135 26 Mar 11:25 jni-config.json
-rw-r--r--  1 foo bar    277 26 Mar 11:25 proxy-config.json
-rw-r--r--  1 foo bar  32132 26 Mar 11:25 reflect-config.json
-rw-r--r--  1 foo bar    461 26 Mar 11:25 resource-config.json
```

Now, we want to compare that `native-image-config/reflect-config.json` with the configuration being produced by the feature. Luckily the feature supports a dump mode where it will put it out on disk for us to see. Add this to the maven `<buildArgs>...</buildArgs>` section or as a parameter in the direct call to `native-image`.

```
-DdumpConfig=/a/b/c/feature-reflect-config.json
```

Then after running the native image build again that file will exist. It is now possible to diff the computed one with the agent one. The scripts folder in spring-graal-native contains a compare script:

```
~/spring-graal-native/scripts/reflectCompare.sh feature-reflect-config.json native-image-config/reflect-config.json > diff.txt
```

This will produce a summary of the differences. It understands the format a little better than just doing a 'diff':

```
$ tail diff.txt
...
Summary:
In first but not second: 395
In second but not first: 69
In both files but configured differently: 51
In both files and configured the same: 67
```

We might search that for what entries are in the agent file that aren't in the computed file for Spring:

```
grep "^> org.spring" diff.txt
```
This will show data like this:

```
> org.springframework.context.ApplicationEventPublisherAware setFlags:[allPublicMethods]
> org.springframework.context.ApplicationListener setFlags:[allPublicMethods]
> org.springframework.context.EnvironmentAware setFlags:[allPublicMethods]
> org.springframework.context.SmartLifecycle setFlags:[allPublicMethods]
> org.springframework.core.annotation.AliasFor setFlags:[allDeclaredMethods]
> org.springframework.core.annotation.SynthesizedAnnotation
```

These can be crafted into a config file for the project:

```
mkdir -p src/main/resources/META-INF/native-image
```

Now create `src/main/resources/META-INF/native-image/reflect-config.json` with content like this (just including the first one from the diff in this example):

```
[
{"name":"org.springframework.context.ApplicationEventPublisherAware","allPublicMethods":true}
]
```

As we add the ones found in the diff we can rebuild the native-image each time and see which help.  Once computed, we can create a hint in the feature configuration project that captures this knowledge (see the [extension guide](ExtensionGuide.md) for more info on that) or, if it is more related to this specific application than the infrastructure, we might leave that `reflect-config.json` in the project and commit it to our repository alongside the source for future use.

