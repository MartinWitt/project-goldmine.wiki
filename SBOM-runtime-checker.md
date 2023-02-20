Given an SBOM check if all loaded classes are allowed. The SBOM must contain a list of all allowed package or classes.
If there is a not allowed dependency loaded, print a warning or system.exit().
A java agent has access to the instrumentation api. The instrument API provides access to all loaded classes. An agent is also easy to added to a running system.
https://docs.oracle.com/en/java/javase/11/docs/api/java.instrument/java/lang/instrument/Instrumentation.html#getAllLoadedClasses()