If you encounter errors (for example, "Error #2032") downloading SDKs through Moonshine (or Moonshine App Store Helper for macOS), your JDK or JRE may be missing the unlimited strength encryption keys.

First, try installing the latest Java 8 SDK.  If that does not work (or you cannot update for some reason), then you may be able to resolve the errors by installing JCE in your Java installation:

Java 7: http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html
Java 8: http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html

JCE will enable unlimited key lengths for HTTPS connnections from Java.

These downloads will contain US_export_policy.jar and local_policy.jar. These JAR files should be copied to this directory:

- JRE: %JAVA_HOME%/lib/security
- JDK: %JAVA_HOME%/jre/lib/security

Before you copy the files, make a backup of the existing US_export_policy.jar and local_policy.jar, so that you can revert later if necessary.

You can see the related issue [here](https://github.com/prominic/Moonshine-IDE/issues/119)
