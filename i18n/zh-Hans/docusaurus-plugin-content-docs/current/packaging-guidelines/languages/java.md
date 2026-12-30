---
id: languagesjava
title: Java
description: 这个文档讲述了 openRuyi 的 Java 打包指南。
slug: /guide/packaging-guidelines/languages/Java
---

# Java 打包指南

本文介绍 Java 库和应用程序的打包方法。使用 `pom.xml` 构建的项目，另请参阅 [Maven 构建系统](/docs/guide/packaging-guidelines/BuildSystems/maven)。

## 包命名

源码包按[命名规则](/docs/guide/packaging-guidelines/Naming)使用上游项目名。`SPECS` 下的目录名、去掉 `.spec` 后缀的文件名和 `Name` 应保持一致。上游名称中的数字应保留，例如 `slf4j`、`antlr3` 和 `antlr4`。父 POM 名称中的 `-project` 后缀通常可以省略。

一个项目可以发布多个 Maven 构件。声明依赖时，`groupId` 和 `artifactId` 以构件的 POM 为准。例如，Apache Commons Configuration 2.x 的源码包名为 `apache-commons-configuration`，依赖该库时使用上游的构件名。

```specfile
BuildRequires:  mvn(org.apache.commons:commons-configuration2)
```

`commons-configuration2` 中的 `2` 是 `artifactId` 的一部分。这条依赖没有指定版本。

### 兼容包

几个项目在 POM 中指定了同一个库的不同版本时，先试用仓库中的版本。只要这些项目都能正常编译和运行，维护一个源码包即可。

首次引入多个互不兼容的系列时，新版使用基础包名，旧版加上短横线和能区分各系列的最短版本号。完整版本号写在 `Version` 中。

| 上游项目 | 默认版本 | 兼容版本 |
| --- | --- | --- |
| Apache Commons Collections | `apache-commons-collections` (4.x) | `apache-commons-collections-3` (3.x) |
| Scala | `scala` (2.13) | `scala-2.12` (2.12) |

Scala 2.12 和 2.13 的二进制接口不同，因此包名需要写到次版本。构件名中的 `_2.12` 和 `_2.13` 也要保留。

假设 `foo` 提供 2.x，`foo-1` 提供 1.7，现在还需要并行提供 1.6。

* 若尚未发布，两个兼容包分别命名为 `foo-1.7` 和 `foo-1.6`。
* 若 `foo-1` 已发布，通常保留原名和已有的 Maven 坐标，另加 `foo-1.6`。例如，`mvn(org.example:foo:1)` 仍由 `foo-1` 提供，新增的包提供 `mvn(org.example:foo:1.6)`。

兼容包应能同时安装。JAR、POM、启动脚本和符号链接的路径不能相互覆盖。已发布的软件包改名或拆分时，按[软件包拆分规范](/docs/guide/packaging-guidelines/SplitPackage)处理升级。未发布过的旧包名无需添加 `Obsoletes` 或 `Provides`。

## 源码和子包

优先使用上游完整的[源码包](/docs/guide/packaging-guidelines/SourceURL)或对应发布标签的源码快照。`*-sources.jar` 往往缺少构建脚本、资源文件或代码生成器。通过 HTTP 或 HTTPS 单独下载的 POM 也要按[打包规范](/docs/guide/packaging-guidelines)标注 `#!RemoteAsset` 和 SHA-256 校验值。

同一次发布的多个模块通常用一份 spec 构建，按功能[拆分子包](/docs/guide/packaging-guidelines/SplitPackage)。子包按 `%{name}-<feature>` 命名。

* 需要并行维护两套不兼容的代码时，每个系列使用独立的源码包。
* 如果只需提供多个版本的父 POM 或 BOM (依赖版本清单)，可以共用一个源码包。各版本的依赖管理或插件配置有差异时，分别安装对应的 POM。

为已有的原生库增加 Java 绑定时，先使用发行版现有版本。两者共用源码时，将 Java 绑定打成子包。若工具链需要先构建原生库，可用同一个构建条件控制 Java 依赖、构建步骤和文件清单。核对两种配置下原生库的 RPM 名称和提供的 SONAME。确需升级原生库时，查明哪些包依赖旧的 SONAME，单独安排联动重建。

只有模块需要不同的构建环境或构建顺序时，才考虑使用 `_multibuild`。例如，先构建 Hadoop 基础库，再构建 HBase，最后构建依赖 HBase 的 Hadoop 时间线模块。OBS 为各变体分别分配发行号。时间线模块若要精确依赖 Hadoop，应使用构建环境中已安装的 Hadoop RPM 的版本和发行号。

## 依赖关系

### JDK 和运行时

构建时使用发行版默认 JDK。直接调用 `javac`、`jar`、`javadoc` 或使用 JNI 头文件时，应声明对 `java-devel` 的构建依赖。

```specfile
BuildRequires:  java-devel
```

通过 `PATH` 调用工具。构建脚本需要指定 JDK 目录时，使用 `%{java_home}`。`javac --release` 和 `maven.compiler.release` 指定编译目标。只要默认 JDK 支持该目标，就无需指定其他版本的 JDK。

`java-devel` 依赖 `java-headless`。`java` 和 `java-openjdk` 由完整的 OpenJDK 主包提供，还会引入 JMOD、源码和示例。只需要其中某个文件时，可用 `rpm -qf` 查找提供它的子包。

库的运行时依赖通常由 RPM 自动生成。如果命令行程序只需要无图形界面的运行时，且 RPM 未生成此项依赖，在对应子包中补充 `Requires: java-headless`。安装后还要调用 `javac` 的工具需要 `Requires: java-devel`。

### Maven 构建依赖

使用 `BuildSystem: maven` 时，添加 `BuildRequires: maven-local`。`maven-local` 已依赖 `java-devel`。如果 spec 还直接调用 JDK 工具，可以同时声明这两项。

按启用的模块和 profile 声明所需的库、父 POM、导入的 BOM、插件和测试依赖。

| 构件 | 构建依赖 |
| --- | --- |
| JAR | `BuildRequires:  mvn(org.apache.commons:commons-lang3)` |
| 父 POM 或 BOM | `BuildRequires:  mvn(org.apache.commons:commons-parent:pom:)` |
| Maven 插件 | `BuildRequires:  mvn(org.apache.felix:maven-bundle-plugin)` |
| 带 `tests` 分类器的 JAR | `BuildRequires:  mvn(org.apache.tez:tez-tests::tests:)` |

一般使用无版本的 `mvn(...)`。确实要求最低版本时，将约束写在括号外，例如 `BuildRequires:  mvn(org.apache.commons:commons-lang3) >= 3.19.0`。

构建时直接调用 `kotlinc`，应声明 `BuildRequires:  kotlin-compiler`。通过 Maven 使用 Kotlin 标准库时，另行声明 `BuildRequires:  mvn(org.jetbrains.kotlin:kotlin-stdlib)`。

带 `tests` 分类器的构件也可能用于编译主程序。例如，Hive 用到了 `tez-tests` 中的 `MiniTezCluster`，即使不运行测试也需要这个构件。

若必须保留[已退役的 Apache Derby](https://db.apache.org/derby/) 等依赖，请在 PR 中说明上游维护状态、使用该依赖的模块和受影响的功能，并区分编译依赖和运行时依赖。

### 兼容版本

同一无版本坐标应只有一个默认提供者。当两个系列的 `groupId` 和 `artifactId` 相同时，应在安装构件前用 `%mvn_compat_version` 区分。例如，Tomcat 9 和 11 都提供 `org.apache.tomcat:tomcat-jasper`，但使用的 Servlet API 不同。

`tomcat` 用 `""` 保留无版本坐标，同时提供系列号和完整版本号。

```specfile
%mvn_compat_version 'org.apache.tomcat:*' "" 11 %{version}
```

在 `tomcat-9` 中只提供带版本的坐标。

```specfile
%mvn_compat_version 'org.apache.tomcat:*' 9 %{version}
```

使用 `javax.servlet` 的程序如需 Tomcat 9 的 Jasper，应在坐标中指定系列号。

```specfile
BuildRequires:  mvn(org.apache.tomcat:tomcat-jasper:9)
```

`%mvn_compat_version` 只映射构件版本。给同一份 JAR 增加兼容版本前，应确认下游使用的 API 和二进制接口兼容。可以用 `rpm -q --provides` 查看已安装包提供的坐标。

### 运行时依赖

检查成品 RPM 的依赖和提供项。启动脚本、配置文件或反射加载的库可能需要在对应子包中手动补充 `Requires`。

```bash
rpm -qp --provides library.rpm
rpm -qp --requires application.rpm
```

即使 JNI 库的 ELF 文件没有 `SONAME`，RPM 也可能按文件名自动生成 `Provides`。检查成品 RPM，确认该库为 Java 包私有后，用 `%__provides_exclude_from` 只过滤该文件或其私有目录。核对 Maven 坐标和对所链接系统库的依赖是否保留。

两种配置提供相同坐标时，可用 RPM 能力区分其中一种独有的功能。例如，包含 Zstd 适配类的 Commons Compress 可声明 `Provides: apache-commons-compress(zstd)`。使用这些类的下游保留 Maven 依赖，并按需增加对该能力的构建或运行时依赖。

## 构建系统

采用标准 Maven 生命周期的包优先使用 [`BuildSystem: maven`](/docs/guide/packaging-guidelines/BuildSystems/maven)。纯 Java 包通常使用 `BuildArch: noarch`。含 JNI 库或在 JAR 中嵌入原生代码的包应按目标架构构建。

将直接调用 `%mvn_build` 的写法改为声明式构建时，把 `--` 前的包装脚本选项移到 `xmvn_opts` 中。`--` 后的 Maven 参数各写一行 `BuildOption(build)`。构建系统会自动添加分隔符。

移植其他发行版的 spec 时，用 `rpmspec -P` 核对 JDK 和构建参数。逐项检查[补丁](/docs/guide/packaging-guidelines/Patch)、依赖过滤和跳过测试的条件。只为自举所需的修改应限于自举分支。

使用其他工具重建 Kotlin 库时，保留上游的模块名。更改模块名可能改变编译器生成的方法名。可用 `jar tf` 查看 `META-INF/*.kotlin_module` 条目，用 `javap -s` 比较方法签名。

### 自举

编译器、注解处理器和构建插件有时需要自身才能构建。优先使用仓库中已有的兼容工具。首次构建确需上游预编译工具时，在 spec 中说明用途、来源和许可证，按源码规范校验下载文件。

以编译器为例，`%bcond bootstrap 1` 表示默认启用自举。将引导工具的来源和使用它的步骤放在 `%if %{with bootstrap}` 中。指定 `--without bootstrap` 时，改用仓库中的编译器。两种方式都从源码编译，打包时只安装本次构建的编译器。

随编译器安装的私有运行库应注明来源、版本和许可证。私有副本不注册为公共 Maven 构件。若其他工具在自举时也需要使用这些副本，应说明使用范围。

例如，Kotlin 随包提供私有的 IntelliJ 解析库、OpenTelemetry 接口和协程运行库。JUnit 自举时会把其中的协程 JAR 复制到构建目录下的临时 Maven 仓库。关闭自举后，JUnit 使用发行版提供的协程库。

分批引入工具链时，分别检查构建依赖和安装依赖。例如，`javapackages-tools` 可以先于 Maven 构建，但要等 Maven 库、XMvn 和插件就绪后，才能安装其 `maven-local` 子包并用它构建下游。

可以用 `rpmspec` 比较两种构建方式的依赖。

```bash
rpmspec -q --buildrequires package.spec
rpmspec -q --buildrequires --without bootstrap package.spec
```

## 文件列表

供其他包使用的 Java 库通常需要安装 JAR、POM 和 XMvn 元数据。与架构无关的 JAR 安装到 `%{_javadir}`，POM 安装到 `%{_mavenpomdir}`，XMvn 元数据安装到 `%{_datadir}/maven-metadata`。

`%mvn_install` 为主包生成 `.mfiles`，为子包生成 `.mfiles-<subpackage>`。在各自的 `%files` 中引用相应的清单。文档和许可证另行列出。下例将 `%doc` 放在 `%license` 之前。

```specfile
%files -f .mfiles
%doc README.md
%license LICENSE
```

使用其他构建工具生成 JAR 时，可以用 `%mvn_artifact` 登记同一版本的 POM 和 JAR，再调用 `%mvn_install`。只提供 POM 时省略 JAR 路径。

```specfile
%install
%mvn_artifact pom.xml build/library.jar
%mvn_install
```

## 检查软件包

* 在干净的构建环境中安装库，检查下游能否通过 `mvn(...)` 离线编译。并行安装兼容包时，分别核对默认坐标和带版本坐标解析到的 JAR。
* 启动安装后的应用程序，检查类路径和 JAR 符号链接。若使用 Java 模块或 OSGi，核对模块描述符或清单与 `jpms(...)`、`osgi(...)` 提供项是否一致。
* 在目标架构上调用 JNI 方法。若符号解析失败，可用 `javac -h` 生成头文件，对照动态库导出的符号。
