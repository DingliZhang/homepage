---
id: buildsystemmaven
title: Maven
description: This document explains how to use the maven declarative build system when packaging software for openRuyi.
slug: /guide/packaging-guidelines/BuildSystems/maven
---

# Maven

Prefer `BuildSystem: maven` for projects that use a `pom.xml` and the standard Maven lifecycle. By default, RPM unpacks the sources and applies patches in `%prep`, calls `%mvn_build` in `%build` and calls `%mvn_install` in `%install`. Maven reads the POM directly, so `%conf` rejects `BuildOption(conf)` arguments. XMvn resolves artifacts offline from RPMs installed in the build environment.

## Dependencies

Packages using the `maven` build system typically need the following build dependency.

```specfile
BuildRequires:  maven-local
```

`maven-local` pulls in the default JDK, XMvn, Java packaging macros, and common Maven plugins. Declare additional libraries, parent POMs, BOMs, plugins, and test dependencies separately. For Maven coordinates and JDK selection, see the [Java Packaging Guidelines](/docs/guide/packaging-guidelines/languages/Java).

If an application invokes `mvn` at runtime, declare `Requires: maven`. The `maven-lib` package provides the Maven core libraries. Applications using Maven APIs directly should depend on the appropriate `mvn(...)` capabilities.

## Example

Consider a pure Java library that depends on Apache Commons Lang. Its build skips Javadoc and uses the upstream `skipSBOM` property. The original spec contains these two stages.

```specfile
%build
%mvn_build -j -- -DskipSBOM

%install
%mvn_install
```

With `BuildSystem: maven`, omit both stages. Define `xmvn_opts` before the `Name` tag and pass the Maven property through `BuildOption(build)`.

```specfile
%global xmvn_opts -j

BuildArch:      noarch
BuildSystem:    maven

BuildOption(build):  -DskipSBOM

BuildRequires:  maven-local
BuildRequires:  mvn(org.apache.commons:commons-lang3)

%files -f .mfiles
```

The wrapper option `-j` skips Javadoc generation and installation. It leaves the test settings unchanged.

## Preparation Stage

When using the default unpacking and patching steps, append POM changes in `%prep -a`. In this example, RPM applies the patches before removing a plugin used only to publish to Maven Central.

```specfile
%prep -a
%pom_remove_plugin org.sonatype.central:central-publishing-maven-plugin
```

A plain `%prep` section replaces the default steps. Prefer `BuildOption(prep)` to adjust the source directory or patch options. If these options are insufficient, define `%prep` explicitly, handle unpacking and patching there, and explain why in a spec comment.

For changes to dependencies, plugins or modules, prefer `%pom_change_dep`, `%pom_remove_plugin` or `%pom_disable_module`. For multi-module projects, check the parent POM, individual modules and enabled profiles. Append a module directory to limit a change to that module. Before removing a plugin, check whether it also generates resources, module descriptors or attached artifacts.

Document each patch or link to its upstream source as described in the [patch guidelines](/docs/guide/packaging-guidelines/Patch). Place individual `Patch` tags after `BuildSystem` and before `BuildOption` and `BuildRequires`. For more than three patches, prefer `%patchlist` before `%description`.

## Build Stage

The `%build` stage calls `%mvn_build`. By default, it runs Maven offline through the `verify` phase.

Use `xmvn_opts` for options that the `%mvn_build` wrapper processes. Use one `BuildOption(build)` line per Maven argument, in order, with two spaces after the colon. Omit `--` from `BuildOption(build)`. The build system inserts it before the first Maven argument.

For example, the wrapper uses `-f` to skip test compilation and execution. Maven uses `-f` to select a POM. This example also skips Javadoc.

```specfile
%global xmvn_opts -j -f

BuildSystem:    maven
BuildOption(build):  -f
BuildOption(build):  api/pom.xml
```

When calling `%mvn_build` directly, keep the separator before Maven arguments. The equivalent call is `%mvn_build -j -f -- -f api/pom.xml`. With no Maven arguments, omit `--`.

Other wrapper options include `-i` to skip the XMvn install goal and `-G` to run extra goals after the default goals. For example, HBase uses `%global xmvn_opts -j -G assembly:single` and passes `-DskipTests` to Maven to keep the test JARs needed by the assembly.

A plain `%build` section replaces the default build command, so `BuildOption(build)` has no effect there. Use `%build -p` or `%build -a` to run extra commands before or after the default build.

### Multi-Module Projects

A single build can produce several JARs. Use `%build -p` to assign artifacts to subpackages before the build. For example, the following line assigns the `avro-mapred` artifact to the `mapred` subpackage.

```specfile
%build -p
%mvn_package :avro-mapred mapred
```

When making a module optional, apply the same build condition to its `BuildRequires`, module selection, distribution assembly, and `%files` entries. Before disabling a module, check dependent modules and service registrations under `META-INF/services`.

## Installation Stage

The `%install` stage calls `%mvn_install`. It reads `.xmvn-reactor`, installs JARs, POMs, and XMvn metadata into `%{buildroot}`, and generates file lists. Use `BuildOption(install):  -X` for installer debug output.

Use `%files -f .mfiles` for the main package and the corresponding file list for each subpackage. For example, a declared `mapred` subpackage uses the following file list.

```specfile
%files mapred -f .mfiles-mapred
```

Use `%install -a` to install extra launchers and list them in the appropriate `%files` section.

The default build generates Javadoc. Declare its build dependencies and omit `-j` from `xmvn_opts`. Large API documentation sets can go in a separate `%{name}-doc` subpackage following the [naming guidelines](/docs/guide/packaging-guidelines/Naming). XMvn still names the file list `.mfiles-javadoc`.

```specfile
%package doc
Summary:        API documentation for %{name}

%description doc
Javadoc for the public API of %{name}.

%files doc -f .mfiles-javadoc
```

When using the Maven Shade Plugin, check the installed POM for references to internal modules used only to assemble the JAR. If upstream publishes a separate POM for the assembled JAR, use `%mvn_artifact` to register the pair once.

## Testing

Maven normally runs tests in `%build`. Avoid running them again in `%check`. RPM’s `--nocheck` skips the `%check` stage and leaves Maven tests in `%build` and test dependencies unchanged.

Keep upstream tests that can run in the build environment. If an external service or resource is unavailable, explain why in the spec and skip only the affected tests.

If a consumer needs a JAR with the `tests` classifier, pass `-DskipTests` to Maven to skip test execution by Surefire while retaining test compilation.

```specfile
BuildOption(build):  -DskipTests
```

Check for a binding to the `test-jar` goal or another step that produces the artifact. Use `rpm -qp --provides` to check that the resulting RPM provides the required classifier. Custom test plugins may need separate options.

If the build can also skip test compilation, add `-f` to `xmvn_opts`. This example retains the default Javadoc setting.

```specfile
%global xmvn_opts -f
```

`%mvn_build -f` sets `-Dmaven.test.skip=true` and changes the default goal from `verify` to `package`. Keep the `verify` phase if it produces any required artifacts.

With `--without tests`, `%mvn_build` also adds `-f`. Adding `-DskipTests` on top of it does not restore test compilation. If a test subpackage is missing its `.mfiles-<subpackage>` list at install time, check the expanded build command and the JARs it produced.

Use `%bcond tests 1` for tests enabled by default. Guard test-only `BuildRequires` and any corresponding `%check` steps with `%if %{with tests}`.

For tests disabled by default, `%bcond tests 0` sets the condition but does not pass `-f` to the wrapper. Define the condition before `xmvn_opts`. This example skips Javadoc in both modes and avoids adding a second `-f` when the user specifies `--without tests`.

```specfile
%bcond tests 0
%global xmvn_opts -j%{!?with_tests:%{!?_without_tests: -f}}
```

Compare the dependencies and build commands from `rpmspec -P package.spec`, `rpmspec -P --with tests package.spec` and `rpmspec -P --without tests package.spec`.

## Troubleshooting Offline Dependencies

* For missing parent POMs and BOMs, follow the parent and import chains. Entries under `dependencyManagement` can specify versions and scopes without introducing a dependency.
* If a plugin cannot load a class, check its own `dependencies`. Maven may resolve plugin dependencies even when tests are skipped.
* For missing generated classes, check `annotationProcessorPaths` in `maven-compiler-plugin` and verify that the processors needed by the main sources are enabled.
* If the compiler cannot find a method that exists in an installed library, identify the JAR that supplied the class and check the order of entries on the compiler's class path.
* After a successful build, compare XMvn’s `.xmvn-builddep` with the spec to check for missing direct dependencies.

## Build System Macro Files

`rpm-config-openruyi` provides `%{_rpmmacrodir}/macros.maven`, which defines the following stage macros.

```specfile
%buildsystem_maven_conf() %{?1:%{error:BuildOption(conf) is unsupported for maven}}
%buildsystem_maven_build() %mvn_build %{?1:-- %*}
%buildsystem_maven_install() %mvn_install %*
```

`javapackages-bootstrap` sets the paths to the bootstrap tools through `%{jpb_env}` and `%{java_home}`. Inspect the active build macro with `rpm --eval '%{macrobody:buildsystem_maven_build}'` and the expanded commands with `rpmspec -P package.spec`.
