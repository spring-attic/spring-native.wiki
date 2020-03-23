# Troubleshooting

Whilst trying to build native images various things can go wrong, either at image build time or at runtime when attempting to launch the built image. Usually the problem is a lack of configuration - GraalVM native-image wasn't told about the application intending to reflectively call something or load a resource. But there can also be more serious problems, native-image crashing or the application using a third party library that includes code not compatible with native-image.

This page will explore some of the errors that can encountered and any fixes or workarounds possible.  The two main sections of this page are problems at image build time and problems at image runtime.

The Spring team is actively working with the Graal team on issues, those currently open can be seen [here](https://github.com/oracle/graal/projects/2?card_filter_query=label%3Aspring). This page tracks spring labelled issues on the Graal issue tracker.


## native-image is failing

### out of memory when building the native image

native-image consumes a lot of RAM. We have most success on 32G RAM desktop machines. 16G is possible for smaller samples but 8G machines are likely to hit problems more often.


### Weird crash


```
Exception during JVMCI compiler initialization:
Exception in thread "main": java.lang.ExceptionInInitializerError
java.lang.ExceptionInInitializerError
	at com.oracle.svm.core.hub.ClassInitializationInfo.initialize(ClassInitializationInfo.java:290)
	at java.lang.Class.ensureInitialized(DynamicHub.java:496)
	at java.lang.System.getenv(System.java:897)
	at org.graalvm.libgraal.jni.JNIUtil.traceLevel(JNIUtil.java:268)
	at org.graalvm.libgraal.jni.JNIUtil.trace(JNIUtil.java:292)
	at org.graalvm.libgraal.jni.HotSpotToSVMScope.<init>(HotSpotToSVMScope.java:114)
	at org.graalvm.compiler.hotspot.management.libgraal.HotSpotGraalManagement.defineClassesInHotSpot(HotSpotGraalManagement.java:170)
	at org.graalvm.compiler.hotspot.management.libgraal.HotSpotGraalManagement.initialize(HotSpotGraalManagement.java:115)
	at org.graalvm.compiler.hotspot.HotSpotGraalRuntime.<init>(HotSpotGraalRuntime.java:178)
	at org.graalvm.compiler.hotspot.HotSpotGraalCompilerFactory.createCompiler(HotSpotGraalCompilerFactory.java:156)
	at org.graalvm.compiler.hotspot.HotSpotGraalCompilerFactory.createCompiler(HotSpotGraalCompilerFactory.java:134)
	at org.graalvm.compiler.hotspot.HotSpotGraalCompilerFactory.createCompiler(HotSpotGraalCompilerFactory.java:52)
	at jdk.vm.ci.hotspot.HotSpotJVMCIRuntime.getCompiler(HotSpotJVMCIRuntime.java:599)
	at jdk.vm.ci.hotspot.HotSpotJVMCIRuntime.compileMethod(HotSpotJVMCIRuntime.java:667)
	at com.oracle.svm.jni.JNIJavaCallWrappers.jniInvoke_VA_LIST_Nonvirtual:Ljdk_vm_ci_hotspot_HotSpotJVMCIRuntime_2_0002ecompileMethod_00028Ljdk_vm_ci_hotspot_HotSpotResolvedJavaMethod_2IJI_00029Ljdk_vm_ci_hotspot_HotSpotCompilationRequestResult_2(JNIJavaCallWrappers.java:0)
Caused by: java.lang.ArrayIndexOutOfBoundsException: Index 83 out of bounds for length 82
	at com.oracle.svm.jni.functions.JNIFunctions.SetObjectArrayElement(JNIFunctions.java:683)
	at java.lang.ProcessEnvironment.environ(ProcessEnvironment.java)
	at java.lang.ProcessEnvironment.<clinit>(ProcessEnvironment.java:70)
	at com.oracle.svm.core.hub.ClassInitializationInfo.invokeClassInitializer(ClassInitializationInfo.java:350)
	at com.oracle.svm.core.hub.ClassInitializationInfo.initialize(ClassInitializationInfo.java:270)
	... 14 more
Error: Image build request failed with exit status 255
```

This has been seen with Graal 20.0 - current workaround is just to re-run, it is intermittent.


## the built image will not run 


### missing resource bundles

In some cases when there is a problem the error message will try to tell you exactly what to do:

```
Caused by: java.util.MissingResourceException:
  Resource bundle not found javax.servlet.http.LocalStrings. 
  Register the resource bundle using the option 
    -H:IncludeResourceBundles=javax.servlet.http.LocalStrings.
```

Here it is clear we should add `-H:IncludeResourceBundles=javax.servlet.http.LocalStrings` to the `<buildArgs>` section in the `pom.xml`.


### ClassNotFoundException

```
Caused by: java.lang.ClassNotFoundException: 
  org.apache.catalina.authenticator.jaspic.AuthConfigFactoryImpl
	at com.oracle.svm.core.hub.ClassForNameSupport.forName(ClassForNameSupport.java:60) ~[na:na]
```

This indicates the native-image build wasn't told about the reflective need for a type and so did not include the data to satisfy a request to access it at runtime.

If using the agent, it can be a sign the agent is missing something (this particular message here was collected whilst debugging [issue 2198](https://github.com/oracle/graal/issues/2198)).

Options to address it:

- download a new version of GraalVM that includes a fixed agent.
- raise a bug against the `spring-graal-native` project as a key aim of the feature is to make sure these things get registered.  If not 'obvious' that it should be registered then it may be necessary for a new or expanded hint to the added to the `spring-graal-native-configuration` project (see the [extension guide](wiki/ExtensionGuide) for more into if you want to explore that)
- manually add it.  The native-image run will pick up any configuration it finds. In this case just create a `reflect-config.json` under a `META-INF/native-image` folder structure and ensure that is on the classpath. This is sometimes easiest just by creating it in your project `src/main/resources` folder (so `src/main/resources/META-INF/native-image/reflect-config.json`). An entry to satisfy the above error would look like this. Note there are various access options to specify. Here we are setting `allDeclaredConstructors` and `allDeclaredMethods`. We might need `allDeclaredFields` if the code is intending to reflect on those too.
  
```
[
{
 "name":"org.apache.catalina.authenticator.jaspic.AuthConfigFactoryImpl",
 "allDeclaredConstructors":true,
 "allDeclaredMethods":true
}
]
```

Recompiling should pick up this extra config and the resultant image will include metadata to satisfy reflection of `AuthConfigFactoryImpl`


### Where has my logging gone?

In standard operation native-image uses a server to optimize compilation speeds. Using the server has been known to produce native images that are missing logging. In this case add `--no-server` to the arguments being passed to native-image.

