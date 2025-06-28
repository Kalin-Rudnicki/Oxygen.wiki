
# oxygen-quoted

## Summary

A wrapper around the `oxygen.quoted.Quotes.reflect` api, which instead declares these types as top-level definitions.  
If you are familiar with `import quotes.reflect.*`, you would get almost the exact same behavior by switching to `import oxygen.quoted.*`.  
The primary motivation for this library is the inner-class nature of `quotes.reflect` makes it very difficult to write helpers, and share code across files.

Check out the [macro video series](https://youtube.com/playlist?list=PLdN_zFyLBVR8jQFNsBzwdPKxIZhD033oa&si=6tFRh1cJG3F4Nb24) for some good examples to get started!

## Use This Library

[Badge-SonatypeReleases]: https://img.shields.io/maven-central/v/io.github.kalin-rudnicki/oxygen-quoted_3?style=for-the-badge&label=Latest%20Version&color=%235E9E1A
[Link-SonatypeReleases]: https://central.sonatype.com/artifact/io.github.kalin-rudnicki/oxygen-quoted_3/versions
[![Release Artifacts][Badge-SonatypeReleases]][Link-SonatypeReleases]

```scala
libraryDependencies += "io.github.kalin-rudnicki" %% "oxygen-quoted" % "<latest-version-above>"
```

## Highlights

TODO
