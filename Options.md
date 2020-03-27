The behaviour of GraalVM native can be tweaked via options. These are passed to `native-image` as command line parameters, in a `META-INF/native-image/native-image.properties` file with an `Arg` key or via the `<buildArgs>..</buildArgs>` block when invoking via maven.

## Options recommended by default

- `--no-server` means do not use image-build server which can be sometimes unreliable.

- `--initialize-at-build-time` by default initialize classes at build time.

- `--verbose` makes image building output more verbose.

- `--no-fallback` enforce native image only runtime and disable fallback on regular JVM

- `-H:+ReportExceptionStackTraces`

- `--allow-incomplete-classpath` allows image building with an incomplete class path and reports type resolution errors at run time when they are accessed the first time, instead of during image building.

- `--report-unsupported-elements-at-runtime` reports usage of unsupported methods and fields at run time when they are accessed the first time, instead of as an error during image building.

## Feature options

The current options are:

- `-DremoveUnusedAutoconfig=true` removes unused configurations, enabling faster compilation and smaller executables.

- `-Dmode=initialization-only` flips the feature into a lightweight mode that only supplies substitutions and initialization configuration. It will no longer set reflection, resource or proxy data - relying on the project to supply that. This is a good mode for the feature when using the GraalVM agent to  compute the project configuration as discussed [here](wiki/Agent).

- `-Dverbose=true` outputs lots of information about the feature behaviour as it processes auto configuration and chooses which to include.

- `-DavoidLogback=true` avoids Logback configuration.

- `-DremoveYamlSupport=true` removes Yaml support from Spring Boot, enabling faster compilation and smaller executables.

- `-DdumpConfig=/tmp/dump.txt` dumps the configuration to the specified file.

- `-DmissingSelectorHints=warning` switches the feature from a hard error for missing hints to a warning. See the troubleshooting [entry](https://github.com/spring-projects-experimental/spring-graal-native/wiki/Troubleshooting#no-access-hint-found-for-import-selector-xxx) for more details on this.

## Optional options

- `--enable-all-security-services` required for HTTPS and crypto.

- `--static` builds a statically linked executable, useful to deploy on a `FROM scratch` Docker image.
