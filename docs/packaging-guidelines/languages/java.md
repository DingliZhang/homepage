---
id: languagesjava
title: Java
description: This document describes the Java packaging guidelines for openRuyi.
slug: /guide/packaging-guidelines/languages/Java
---

# Java Packaging Guidelines

This guide covers Java libraries and applications. For projects built from a `pom.xml`, see the [Maven build system](/docs/guide/packaging-guidelines/BuildSystems/maven).

## Package Naming

Follow the [naming guidelines](/docs/guide/packaging-guidelines/Naming) and use the upstream project name for the source package. The directory under `SPECS`, the spec filename without the `.spec` suffix and the `Name` tag should match. Keep digits that are part of the upstream name, as in `slf4j`, `antlr3` and `antlr4`. The RPM name can usually omit the `-project` suffix of a parent POM.

One project can publish several Maven artifacts. Use the `groupId` and `artifactId` from the POM of the artifact you need. For example, the source package for Apache Commons Configuration 2.x is `apache-commons-configuration`. A package that uses this library declares the upstream artifact name.

```specfile
BuildRequires:  mvn(org.apache.commons:commons-configuration2)
```

The `2` in `commons-configuration2` is part of the `artifactId`. This dependency is unversioned.

### Compatibility Packages

When POMs specify different versions of the same library, try the version already in the distribution first. Keep a single source package if all consumers build and run with that version.

When introducing several incompatible series together, use the base name for the newest series. For older series, append a hyphen and the shortest version suffix that distinguishes the series. Put the full version in `Version`.

| Upstream project | Default package | Compatibility package |
| --- | --- | --- |
| Apache Commons Collections | `apache-commons-collections` (4.x) | `apache-commons-collections-3` (3.x) |
| Scala | `scala` (2.13) | `scala-2.12` (2.12) |

Scala 2.12 and 2.13 have different binary interfaces, so the suffix includes the minor version. Keep the `_2.12` and `_2.13` suffixes in the artifact names as well.

Suppose `foo` provides 2.x, `foo-1` provides 1.7 and a consumer also needs 1.6.

* Before the first release, name the compatibility packages `foo-1.7` and `foo-1.6`.
* If `foo-1` has already shipped, keep its name and coordinates where possible and add `foo-1.6`. For example, `foo-1` can keep providing `mvn(org.example:foo:1)` while the new package provides `mvn(org.example:foo:1.6)`.

Compatibility packages should be installable together. Their JARs, POMs, launchers and symbolic links must have distinct paths. Follow the [subpackage guidelines](/docs/guide/packaging-guidelines/SplitPackage) when renaming or splitting a published package. Omit `Obsoletes` and `Provides` for names that never shipped.

## Sources and Subpackages

Prefer the complete upstream [source archive](/docs/guide/packaging-guidelines/SourceURL) or a snapshot of the release tag. A `*-sources.jar` often lacks build scripts, resources or code generators. POMs downloaded separately over HTTP or HTTPS also need a `#!RemoteAsset` comment with a SHA-256 checksum as described in the [RPM packaging specification](/docs/guide/packaging-guidelines).

Build modules from the same release with a single spec where possible. [Split them into subpackages](/docs/guide/packaging-guidelines/SplitPackage) by function, using `%{name}-<feature>` for subpackage names.

* Use separate source packages for incompatible implementations that need to coexist.
* Several versions of a parent POM or BOM (bill of materials) can share a source package. Install distinct POMs when their dependency management or plugin settings differ.

When adding Java bindings to an existing native library, start with the version in the distribution. If both use the same sources, build the bindings as a subpackage. Use a single build condition for the Java dependencies, build steps, and file lists when the toolchain needs the native library first. Check the native RPM names and the SONAMEs they provide in both configurations. If a library upgrade is necessary, identify packages that require the old SONAME and plan their rebuilds separately.

Consider separate `_multibuild` flavors only when modules require different build environments or build ordering. For example, build the Hadoop libraries first, then HBase, then the Hadoop timeline module that uses HBase. OBS assigns release numbers independently to each flavor. If the timeline package needs an exact dependency, use the version and release of the Hadoop RPM installed in the build environment.

## Dependencies

### JDK and Runtime

Use the distribution's default JDK. Packages that invoke `javac`, `jar` or `javadoc` directly or use JNI headers should declare a build dependency on `java-devel`.

```specfile
BuildRequires:  java-devel
```

Use the tools on `PATH`. When a script needs a JDK directory, use `%{java_home}`. Both `javac --release` and `maven.compiler.release` specify the compilation target. Keep the default JDK when it supports that target.

`java-devel` requires `java-headless`. The full OpenJDK package provides `java` and `java-openjdk` and also pulls in JMODs, sources and demos. Use `rpm -qf` to identify the subpackage that owns a specific file.

RPM usually generates runtime dependencies for libraries. If a command-line program needs only a headless runtime and RPM does not generate the dependency, add `Requires: java-headless` to its subpackage. An installed tool that calls `javac` needs `Requires: java-devel`.

### Maven Build Dependencies

Add `BuildRequires: maven-local` when using `BuildSystem: maven`. The `maven-local` package already requires `java-devel`. A spec that also invokes JDK tools directly can declare both dependencies.

Declare the libraries, parent POMs, imported BOMs, plugins and test dependencies used by the enabled modules and profiles.

| Artifact | Build dependency |
| --- | --- |
| JAR | `BuildRequires:  mvn(org.apache.commons:commons-lang3)` |
| Parent POM or BOM | `BuildRequires:  mvn(org.apache.commons:commons-parent:pom:)` |
| Maven plugin | `BuildRequires:  mvn(org.apache.felix:maven-bundle-plugin)` |
| JAR with the `tests` classifier | `BuildRequires:  mvn(org.apache.tez:tez-tests::tests:)` |

Prefer unversioned `mvn(...)` dependencies. Put a minimum version constraint outside the parentheses when necessary, as in `BuildRequires:  mvn(org.apache.commons:commons-lang3) >= 3.19.0`.

A build that invokes `kotlinc` directly needs `BuildRequires:  kotlin-compiler`. Declare `BuildRequires:  mvn(org.jetbrains.kotlin:kotlin-stdlib)` separately for the standard library if Maven resolves it.

An artifact with the `tests` classifier can be needed to compile the application itself. For example, Hive uses `MiniTezCluster` from `tez-tests` even when the build skips tests.

If a package still needs a retired dependency such as [Apache Derby](https://db.apache.org/derby/), document its maintenance status, affected modules, and features in the pull request. Distinguish build dependencies from runtime requirements.

### Compatibility Versions

Each unversioned coordinate should have a single default provider. If two release series share a `groupId` and `artifactId`, you should distinguish them with `%mvn_compat_version` before installing the artifacts. For example, Tomcat 9 and 11 both provide `org.apache.tomcat:tomcat-jasper` but use different Servlet APIs.

The `tomcat` package uses `""` to keep the unversioned coordinate alongside the series and full version.

```specfile
%mvn_compat_version 'org.apache.tomcat:*' "" 11 %{version}
```

The `tomcat-9` package provides only versioned coordinates.

```specfile
%mvn_compat_version 'org.apache.tomcat:*' 9 %{version}
```

An application using `javax.servlet` that needs Jasper from Tomcat 9 should specify the series in the coordinate.

```specfile
BuildRequires:  mvn(org.apache.tomcat:tomcat-jasper:9)
```

`%mvn_compat_version` only maps artifact versions. Before mapping additional versions to the same JAR, verify API and binary compatibility with consumers. Use `rpm -q --provides` to list the coordinates provided by an installed package.

### Runtime Dependencies

Check the capabilities and requirements of the resulting RPMs. Libraries loaded through launchers, configuration files or reflection may need explicit `Requires` in the relevant subpackage.

```bash
rpm -qp --provides library.rpm
rpm -qp --requires application.rpm
```

Check the RPM’s `Provides` even when a JNI library has no ELF `SONAME`. RPM can still advertise the library by filename. If the library is private to the Java package, use `%__provides_exclude_from` to filter only that file or its private directory. Verify that the Maven coordinates and the requirements on linked system libraries remain intact.

When two configurations provide the same coordinates, an RPM capability can identify a feature available in only one of them. For example, Commons Compress can declare `Provides: apache-commons-compress(zstd)` when it includes the Zstd adapters. Consumers of those classes keep the Maven dependency and require the capability at build time or runtime as needed.

## Build Systems

Prefer [`BuildSystem: maven`](/docs/guide/packaging-guidelines/BuildSystems/maven) for projects that use the standard Maven lifecycle. Pure Java packages normally use `BuildArch: noarch`. Build packages containing JNI libraries or native code embedded in JARs for the target architecture.

When converting a direct `%mvn_build` call, move the wrapper options before `--` to `xmvn_opts`. Put each Maven argument after `--` on its own `BuildOption(build)` line. The build system adds the separator automatically.

When adapting a spec from another distribution, check the JDK and build options with `rpmspec -P`. Review [patches](/docs/guide/packaging-guidelines/Patch), dependency filters and test exclusions. Limit bootstrap workarounds to the bootstrap build.

Preserve the upstream module name when rebuilding a Kotlin library with another tool. Changing it can affect generated method names. Use `jar tf` to inspect the `META-INF/*.kotlin_module` entries and `javap -s` to compare method descriptors.

### Bootstrapping

Compilers, annotation processors and build plugins sometimes require themselves to build. Use a compatible tool from the distribution whenever possible. If the first build needs a prebuilt tool from upstream, document its purpose, origin and license in the spec and verify the download as required for other sources.

For example, a compiler spec can use `%bcond bootstrap 1` to enable bootstrapping by default. Put the source of the bootstrap tool and the steps that use it under `%if %{with bootstrap}`. With `--without bootstrap`, use the compiler from the distribution. In both cases, ship only the compiler built from source during this build.

Document the source, version and license of private runtime libraries shipped with a compiler. Do not register private copies as public Maven artifacts. Document any use by another tool during bootstrapping.

For example, Kotlin ships private copies of the IntelliJ parser, the OpenTelemetry API and the coroutine runtime. The JUnit bootstrap build copies the coroutine JAR into a temporary Maven repository in the build directory. With bootstrapping disabled, JUnit uses the distribution’s coroutine library.

When introducing a toolchain in stages, check build and installation dependencies separately. For example, `javapackages-tools` can build before Maven. Its `maven-local` subpackage needs Maven libraries, XMvn, and plugins before it can be installed and used for downstream builds.

Use `rpmspec` to compare the build dependencies of the two configurations.

```bash
rpmspec -q --buildrequires package.spec
rpmspec -q --buildrequires --without bootstrap package.spec
```

## File Lists

A Java library intended for other packages normally installs a JAR, a POM and XMvn metadata. Install architecture-independent JARs in `%{_javadir}`, POMs in `%{_mavenpomdir}` and XMvn metadata in `%{_datadir}/maven-metadata`.

`%mvn_install` generates `.mfiles` for the main package and `.mfiles-<subpackage>` for each subpackage. Include the corresponding list in each `%files` section. List documentation and licenses separately. The following example lists `%doc` before `%license`.

```specfile
%files -f .mfiles
%doc README.md
%license LICENSE
```

When another build tool produces the JAR, register it with the POM for the same release using `%mvn_artifact`, then run `%mvn_install`. Omit the JAR path for a POM-only artifact.

```specfile
%install
%mvn_artifact pom.xml build/library.jar
%mvn_install
```

## Checking the Package

* Install the library in a clean build environment and build a consumer offline using `mvn(...)`. With compatibility packages installed together, check which JAR each unversioned and versioned coordinate resolves to.
* Run the installed application and check the class path and JAR symlinks. For Java modules or OSGi bundles, compare the module descriptor or manifest with the `jpms(...)` or `osgi(...)` capabilities.
* Exercise JNI methods on the target architecture. If symbol resolution fails, compare the headers generated by `javac -h` with the symbols exported by the native library.
