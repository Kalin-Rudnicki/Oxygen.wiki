
# oxygen-core

## Summary

Provides core helpers for the oxygen ecosystem, including:
- syntax (.some, .asRight, .traverse)
- typeclasses (classic FP typeclasses)
- formatting (IndentedString, ColorString)

## Use This Library

[Badge-SonatypeReleases]: https://img.shields.io/maven-central/v/io.github.kalin-rudnicki/oxygen-core_3?style=for-the-badge&label=Latest%20Version&color=%235E9E1A
[Link-SonatypeReleases]: https://central.sonatype.com/artifact/io.github.kalin-rudnicki/oxygen-core_3/versions
[![Release Artifacts][Badge-SonatypeReleases]][Link-SonatypeReleases]

```scala
libraryDependencies += "io.github.kalin-rudnicki" %% "oxygen-core" % "<latest-version-above>"
```

## Highlights

Get all the important stuff with one of:

```scala
import oxygen.predef.core.*
import oxygen.predef.core.given
import oxygen.predef.color.{*, given}
```

If you are looking for something not exported in the predef, it's probably in one of:

```scala
import oxygen.core.___
import oxygen.core.typeclass.___
import oxygen.core.syntax.___
```
