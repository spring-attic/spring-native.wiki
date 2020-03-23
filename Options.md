# Options

The behaviour of the feature can be tweaked via options. These are passed via `-Dkey=value` settings on the `native-image` direct invocation or via the `<buildArgs>..</buildArgs>` block when invoking via maven. The current options are:


- `-Dverbose=true` will output lots of information about the feature behaviour as it processes auto configuration and chooses which to include.

- `-Dmode=initialization-only` will flip the feature into a lightweight mode that only supplies substitutions and initialization configuration. It will no longer set reflection, resource or proxy data - relying on the project to supply that. This is a good mode for the feature when using the GraalVM agent to  compute the project configuration as discussed (()).


