---
id: buildsystemmaven
title: Maven
description: 这个文档讲述了在 openRuyi 打包时，如何使用名为 maven 的声明式构建系统。
slug: /guide/packaging-guidelines/BuildSystems/maven
---

# Maven

使用 `pom.xml` 和标准 Maven 生命周期的项目，优先采用 `BuildSystem: maven`。默认情况下，RPM 在 `%prep` 中解包并应用补丁，在 `%build` 和 `%install` 中分别调用 `%mvn_build` 和 `%mvn_install`。Maven 直接读取 POM，`%conf` 不接受 `BuildOption(conf)` 参数。XMvn 从构建环境中已安装的 RPM 离线解析构件。

## 依赖

使用 `maven` 构建系统时，通常需要声明以下构建依赖。

```specfile
BuildRequires:  maven-local
```

`maven-local` 引入默认 JDK、XMvn、Java 打包宏和常用的 Maven 插件。额外的库、父 POM、BOM、插件和测试依赖需要分别声明。有关 Maven 坐标和 JDK 的选择，请参阅 [Java 打包指南](/docs/guide/packaging-guidelines/languages/Java)。

应用程序在运行时调用 `mvn` 命令时，应声明 `Requires: maven`。`maven-lib` 提供 Maven 核心库。直接使用 Maven API 的程序应按所需构件声明 `mvn(...)` 依赖。

## 示例

假设一个纯 Java 库依赖 Apache Commons Lang，构建时跳过 Javadoc，并使用上游定义的 `skipSBOM` 属性。原有的 spec 包含以下两个阶段。

```specfile
%build
%mvn_build -j -- -DskipSBOM

%install
%mvn_install
```

改用 `BuildSystem: maven` 后，可以省略这两个阶段。在 `Name` 字段之前定义 `xmvn_opts`，用 `BuildOption(build)` 传入 Maven 属性。

```specfile
%global xmvn_opts -j

BuildArch:      noarch
BuildSystem:    maven

BuildOption(build):  -DskipSBOM

BuildRequires:  maven-local
BuildRequires:  mvn(org.apache.commons:commons-lang3)

%files -f .mfiles
```

包装脚本的 `-j` 选项跳过 Javadoc 的生成和安装，保留原有的测试设置。

## 准备阶段

使用默认的解包和补丁步骤时，在 `%prep -a` 中追加 POM 修改。例如，以下写法会在打完补丁后移除仅用于发布到 Maven Central 的插件。

```specfile
%prep -a
%pom_remove_plugin org.sonatype.central:central-publishing-maven-plugin
```

单独定义 `%prep` 会覆盖默认步骤。调整解包目录或补丁参数时，优先使用 `BuildOption(prep)`。如果声明式选项无法满足需要，再自行定义 `%prep`，在其中处理解包和补丁，并在 spec 中注明原因。

调整依赖、插件或模块时，优先使用 `%pom_change_dep`、`%pom_remove_plugin` 或 `%pom_disable_module`。多模块项目应检查父 POM、子模块和启用的 profile。只需修改某个模块时，在命令末尾指定模块目录。移除插件前，检查它是否还负责生成资源、模块描述符或附加构件。

按[补丁规范](/docs/guide/packaging-guidelines/Patch)说明补丁用途或给出上游链接。单独的 `Patch` 字段放在 `BuildSystem` 之后、`BuildOption` 和 `BuildRequires` 之前。补丁超过三个时，宜在 `%description` 之前使用 `%patchlist`。

## 构建阶段

`%build` 调用 `%mvn_build`，默认离线构建到 `verify` 阶段。

用 `xmvn_opts` 传入由 `%mvn_build` 包装脚本处理的选项。用 `BuildOption(build)` 依次传入 Maven 参数，每个参数单独写一行，冒号后保留两个空格。在 `BuildOption(build)` 中省略 `--`，构建系统会在第一个 Maven 参数前自动加上这个分隔符。

例如，包装脚本用 `-f` 跳过测试的编译和执行，Maven 用 `-f` 选择 POM。下例还跳过了 Javadoc。

```specfile
%global xmvn_opts -j -f

BuildSystem:    maven
BuildOption(build):  -f
BuildOption(build):  api/pom.xml
```

直接调用 `%mvn_build` 时，保留 Maven 参数前的分隔符。上例等价于 `%mvn_build -j -f -- -f api/pom.xml`。没有 Maven 参数时，省略 `--`。

包装脚本还支持用 `-i` 跳过 XMvn 的安装目标，用 `-G` 在默认目标之后运行额外的目标。例如，HBase 使用 `%global xmvn_opts -j -G assembly:single`，并向 Maven 传入 `-DskipTests`，保留组装发行包所需的测试 JAR。

单独定义 `%build` 会替换默认构建命令，此时 `BuildOption(build)` 不生效。需要在默认构建前后执行额外命令时，分别使用 `%build -p` 和 `%build -a`。

### 多模块项目

同一次构建可以生成多个 JAR。需要在构建前分配子包时，可以使用 `%build -p`。例如，以下设置将 `avro-mapred` 构件分配给 `mapred` 子包。

```specfile
%build -p
%mvn_package :avro-mapred mapred
```

可选模块使用构建条件时，同时调整 `BuildRequires`、参与构建的模块、发行包组装清单和 `%files`。省略模块前，还要检查其他模块的依赖和 `META-INF/services` 中的服务注册。

## 安装阶段

`%install` 调用 `%mvn_install`，读取 `.xmvn-reactor`，将 JAR、POM 和 XMvn 元数据安装到 `%{buildroot}`，并生成文件清单。使用 `BuildOption(install):  -X` 可以查看安装器的调试输出。

主包使用 `%files -f .mfiles`。将构件分配给子包后，使用对应的文件清单。例如，已声明的 `mapred` 子包使用以下写法。

```specfile
%files mapred -f .mfiles-mapred
```

安装额外的启动脚本时，可以在 `%install -a` 中追加安装命令，并将脚本列入对应的 `%files`。

默认构建会生成 Javadoc。声明相应的构建依赖，并在 `xmvn_opts` 中省略 `-j`。较大的 API 文档可以按[命名规则](/docs/guide/packaging-guidelines/Naming)单独打包为 `%{name}-doc`。XMvn 生成的文件清单仍名为 `.mfiles-javadoc`。

```specfile
%package doc
Summary:        API documentation for %{name}

%description doc
Javadoc for the public API of %{name}.

%files doc -f .mfiles-javadoc
```

使用 Maven Shade Plugin 合并 JAR 时，检查安装的 POM 是否仍引用只参与组装的内部模块。若上游为合并后的 JAR 另行发布 POM，可用 `%mvn_artifact` 登记这组文件，避免重复登记同一个构件。

## 测试

Maven 通常在 `%build` 阶段执行测试，无需在 `%check` 中重复运行。`--nocheck` 跳过 RPM 的 `%check` 阶段，不影响 `%build` 中的 Maven 测试或测试依赖。

保留构建环境中可以运行的上游测试。若测试所需的外部服务或资源不可用，在 spec 中注明原因，只跳过受影响的测试。

如果下游需要带 `tests` 分类器的 JAR，可以将 `-DskipTests` 传给 Maven。这样会跳过 Surefire 的测试执行，仍然编译测试源码。

```specfile
BuildOption(build):  -DskipTests
```

确认上游配置了 `test-jar` 目标或其他生成该构件的步骤，并用 `rpm -qp --provides` 查看成品 RPM 是否提供所需的分类器。自定义测试插件可能需要单独设置。

如果连测试源码也无需编译，可以在 `xmvn_opts` 中加入 `-f`。下例保留 Javadoc 的默认设置。

```specfile
%global xmvn_opts -f
```

`%mvn_build -f` 设置 `-Dmaven.test.skip=true`，并将默认目标从 `verify` 改为 `package`。如果有必需的构件在 `verify` 阶段生成，应保留该阶段。

`--without tests` 也会使 `%mvn_build` 加上 `-f`。即使另加 `-DskipTests`，测试源码仍会被跳过。如果安装时找不到测试子包的 `.mfiles-<subpackage>` 清单，先检查展开后的构建命令和实际生成的 JAR。

默认启用测试时，使用 `%bcond tests 1`。将仅用于测试的 `BuildRequires` 和相应的 `%check` 步骤放在 `%if %{with tests}` 中。

默认关闭测试时，`%bcond tests 0` 只设置构建条件，包装脚本不会因此收到 `-f`。先声明条件，再定义 `xmvn_opts`。下例在两种配置下都跳过 Javadoc，并避免在显式指定 `--without tests` 时重复传入 `-f`。

```specfile
%bcond tests 0
%global xmvn_opts -j%{!?with_tests:%{!?_without_tests: -f}}
```

用 `rpmspec -P package.spec`、`rpmspec -P --with tests package.spec` 和 `rpmspec -P --without tests package.spec` 对比展开后的依赖和构建命令。

## 排查离线依赖

* 缺少父 POM 或 BOM 时，逐级检查导入和继承关系。`dependencyManagement` 中的条目可以指定版本和作用域，单独出现时不会引入该依赖。
* 缺少构建插件使用的类时，检查插件自身的 `dependencies`。即使跳过测试，Maven 仍可能解析插件依赖。
* 缺少生成的类时，检查 `maven-compiler-plugin` 的 `annotationProcessorPaths`，确认主代码所需的注解处理器仍然启用。
* 编译器找不到已有的方法时，检查实际加载该类的 JAR，并按顺序核对编译器的类路径。
* 构建完成后，可将 XMvn 记录的 `.xmvn-builddep` 与 spec 声明的依赖对照，检查是否遗漏了直接依赖。

## 构建系统宏文件

`rpm-config-openruyi` 提供 `%{_rpmmacrodir}/macros.maven`，其中定义了以下阶段宏。

```specfile
%buildsystem_maven_conf() %{?1:%{error:BuildOption(conf) is unsupported for maven}}
%buildsystem_maven_build() %mvn_build %{?1:-- %*}
%buildsystem_maven_install() %mvn_install %*
```

`javapackages-bootstrap` 通过 `%{jpb_env}` 和 `%{java_home}` 设置自举工具的路径。可用 `rpm --eval '%{macrobody:buildsystem_maven_build}'` 查看当前的构建宏，用 `rpmspec -P package.spec` 核对展开后的命令。
