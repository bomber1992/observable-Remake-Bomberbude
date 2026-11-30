# Observable - Remake 1.0.4

## Dependency compatibility

- Corrected the Jar-in-Jar serialization version ranges for core, JSON and protobuf from `[1.10.0,1.11.0)` to `[1.10.0,2.0.0)`.
- The new range overlaps KLF's `[1.13.0,)` requirement for core and JSON.
- Retained the existing Kotlin compiler, Kotlin stdlib and preferred serialization versions; no mandatory KLF/KotlinForForge dependency added.
- Updated release naming, build script and documentation.
- Excluded generated Gradle, Kotlin and IntelliJ caches from the source distribution.

## Compatibility and validation

Minecraft 26.1.2, NeoForge 26.1.2.74 or newer compatible 26.1.2 builds, Java 25. All application source files and resources are unchanged. The declared dependency conflict is corrected; runtime compatibility has not been tested. See VALIDATION-1.0.4.md.
