# OWASP Dependency-Check 软件使用指南

## 1. 文档说明（Document Information）

| Item | Description |
|---|---|
| Document Name | Dependency-Check User Guide |
| Document Version | v1.0 |
| Tested Software Version | 13.0.1-SNAPSHOT |
| Operating System | Windows 11 |
| Command Environment | PowerShell |
| Build Tool | Maven Wrapper |
| Supported Examples | Maven / Gradle Java Projects |
| Vulnerability Sources | NVD / Sonatype OSS Index |
| Report Formats | HTML / JSON |
| Last Updated | 2026.12.11 |

### 1.1 文档目的

本文档面向首次使用OWASP Dependency-Check的开发人员，提供从软件获取、环境配置、源码构建、漏洞数据库初始化到漏洞扫描及报告分析的完整操作流程。

通过阅读本文档，使用者应能够独立完成以下操作：

- 配置Dependency-Check运行环境。
- 构建及运行Dependency-Check CLI。
- 初始化及更新NVD漏洞数据库。
- 对单一JAR文件进行漏洞扫描。
- 收集及扫描Maven工程依赖。
- 收集及扫描Gradle工程依赖。
- 配置OSS Index并进行联合扫描。
- 查看HTML及JSON漏洞报告。
- 理解漏洞识别、组件归并及漏洞去重结果。
- 排查常见构建及扫描异常。

### 1.2 文档适用范围

本指南主要基于Dependency-Check 13.0.1-SNAPSHOT版本的CLI实验环境。

当前文档不涉及正式Spring Boot应用、Dependency-Check Core 9.0.0集成、图形化界面及Web端封装功能。

不同版本之间可能存在Java API、数据库结构、分析器配置及认证方式差异，应根据实际软件版本进行调整。

---

## 2. 软件介绍（Introduction）

### 2.1 什么是Dependency-Check？

OWASP Dependency-Check是一款开源的软件成分分析工具（Software Composition Analysis，简称SCA），主要用于识别软件项目中的第三方依赖及其关联的公开安全漏洞。

其核心功能包括：

- 软件依赖识别。
- 软件组件及版本分析。
- 已知漏洞匹配。
- 多漏洞数据源查询。
- 漏洞报告生成。
- 漏洞抑制及分析器配置。

Dependency-Check能够辅助开发人员识别第三方依赖中的安全风险，但扫描结果仍需要结合实际组件版本及漏洞适用条件进行复核。

### 2.2 什么是SCA？

软件成分分析主要针对应用程序使用的第三方组件开展安全分析。

例如，一个Java应用可能使用：

- Spring Boot。
- Jackson。
- Tomcat。
- Logback。
- MySQL Connector。
- Nacos Client。

即使应用自身编写的代码不存在明显安全问题，其第三方组件仍可能包含已公开的安全漏洞。

Dependency-Check通过识别这些组件及其版本，并结合漏洞数据源进行分析，帮助开发人员发现潜在安全风险。

### 2.3 软件运行流程

```mermaid
flowchart TD
    A[目标软件工程] --> B[收集项目依赖]
    B --> C[Dependency-Check CLI]
    C --> D[组件及版本识别]
    D --> E[分析器及身份匹配]
    E --> F[NVD漏洞数据]
    E --> G[OSS Index漏洞数据]
    F --> H[漏洞关联及报告整理]
    G --> H
    H --> I[HTML Report]
    H --> J[JSON Report]
    J --> K[后续数据分析及去重]
```

上述流程为软件功能的简化示意，不代表全部分析器的实际执行顺序。

---

## 3. 基础知识（Basic Concepts）

### 3.1 常见术语

| Terminology | Description |
|---|---|
| SCA | 软件成分分析，用于识别第三方组件及其安全风险 |
| CVE | 公开安全漏洞的标识编号 |
| CVSS | 用于评估漏洞严重程度的评分体系 |
| NVD | 美国国家漏洞数据库 |
| OSS Index | 软件组件漏洞查询服务，目前可通过Sonatype Guide兼容接口访问 |
| GAV | Maven组件的GroupId、ArtifactId及Version |
| CPE | 用于描述软件产品及版本的标准化标识 |
| PURL | 用于标识软件包的标准化标识 |
| SHA256 | 用于验证文件内容一致性的哈希值 |
| Evidence | 用于推断组件供应商、产品及版本的识别证据 |
| Analyzer | Dependency-Check中的组件分析器 |
| False Positive | 被报告为漏洞，但实际不适用于目标组件的误报 |
| False Negative | 实际存在漏洞，但未被工具报告的漏报 |
| Suppression | 根据明确规则对特定检测结果进行抑制 |

### 3.2 直接依赖与传递依赖

Direct Dependency（直接依赖）是项目构建配置中直接引入的依赖。

Transitive Dependency（传递依赖）是由其他依赖间接引入的组件。

```mermaid
flowchart TD
    A[Application] --> B[Direct Dependency A]
    A --> C[Direct Dependency B]
    B --> D[Transitive Dependency C]
    B --> E[Transitive Dependency D]
    C --> E
```

仅扫描直接依赖可能无法覆盖完整的运行时组件。

因此，在进行Java应用安全分析时，建议收集完整运行时依赖，并明确记录实际扫描范围。

---

## 4. 环境准备（Environment Preparation）

### 4.1 环境要求

| Software | Purpose | Requirement |
|---|---|---|
| Java JDK | 构建及运行Java软件 | 本实验使用JDK 25运行Dependency-Check |
| Git | 下载及管理源码 | 必须 |
| Maven / Maven Wrapper | 构建Maven工程 | 源码构建时需要 |
| Gradle / Gradle Wrapper | 收集Gradle工程依赖 | 按目标工程要求使用 |
| PowerShell | 执行Windows命令 | 推荐 |
| VS Code | 阅读及编辑代码和文档 | 可选 |
| Internet Access | 下载依赖及访问漏洞数据源 | 首次初始化及在线查询时需要 |

Dependency-Check运行环境与目标工程的Java构建环境可以不同。

例如，本次实验中：

| Operation | Tested Environment |
|---|---|
| Dependency-Check CLI | JDK 25 |
| 历史Gradle 5.3.1工程 | JDK 8 |
| Spring Cloud Alibaba 2023系列 | 计划使用JDK 17或兼容环境 |

不能假设同一个JDK版本适用于所有历史工程。

### 4.2 检查环境

打开PowerShell，执行：

```powershell
java -version

git --version

mvn -version
```

如果系统提示无法识别mvn命令，可以优先检查目标项目是否提供Maven Wrapper。

```powershell
Test-Path ".\mvnw.cmd"
```

如果存在：

```powershell
.\mvnw.cmd -version
```

使用Maven Wrapper时，通常不需要额外安装全局Maven。

### 4.3 Java环境切换

查看已安装的JDK：

```powershell
Get-ChildItem "C:\Program Files\Eclipse Adoptium" -Directory
```

设置当前PowerShell会话的Java环境：

```powershell
$env:JAVA_HOME = "C:\path\to\your\jdk"

$env:Path = "$env:JAVA_HOME\bin;$env:Path"

java -version
```

请将示例路径替换为实际JDK安装路径。

该操作仅修改当前PowerShell会话的环境变量。

---

## 5. 软件获取与安装（Installation and Build）

Dependency-Check可以通过官方发布的软件包直接使用，也可以从GitHub下载源码进行构建。

对于普通使用者，建议优先使用经过确认的官方稳定发布版本。

对于需要研究软件结构及运行机制的开发人员，可以使用源码构建方式。

### 5.1 方式一：下载官方发布版本

访问官方Release页面：

https://github.com/dependency-check/DependencyCheck/releases

选择符合实际使用要求的版本，下载对应CLI发布压缩包并解压。

解压后进入软件目录，检查bin目录中的Windows启动脚本。

```powershell
.\bin\dependency-check.bat --version
```

正式开发或生产环境不建议在未经验证的情况下直接使用SNAPSHOT版本。

### 5.2 方式二：下载源码

```powershell
git clone https://github.com/dependency-check/DependencyCheck.git
```

进入工程目录：

```powershell
cd DependencyCheck
```

检查当前源码版本：

```powershell
git branch --show-current

git rev-parse HEAD

git status --short
```

建议记录实际Git Commit，确保后续构建结果可追溯。

本指南中的13.0.1-SNAPSHOT为实际实验使用的版本，不代表执行上述Clone命令后一定能够获得完全相同的版本。

### 5.3 构建Dependency-Check

在源码根目录执行：

```powershell
.\mvnw.cmd install "-DskipTests=true" "-DskipITs=true"
```

该命令用于构建软件并生成CLI运行产物。

参数说明：

| Parameter | Description |
|---|---|
| install | 构建工程并将产物安装至本地Maven仓库 |
| -DskipTests=true | 跳过相关测试执行 |
| -DskipITs=true | 跳过相关集成测试执行 |

成功完成后，终端应出现：

```text
BUILD SUCCESS
```

注意：跳过测试后构建成功不代表全部自动化测试已经通过。

### 5.4 检查CLI构建产物

```powershell
Test-Path ".\cli\target\release\bin\dependency-check.bat"
```

如果返回True，执行：

```powershell
.\cli\target\release\bin\dependency-check.bat --version
```

本实验环境版本：

```text
Dependency-Check Core version 13.0.1-SNAPSHOT
```

实际版本以终端输出为准。

查看软件支持的参数：

```powershell
.\cli\target\release\bin\dependency-check.bat --help
```

查看高级参数：

```powershell
.\cli\target\release\bin\dependency-check.bat --advancedHelp
```

---

## 6. 目录及路径配置（Directory Configuration）

### 6.1 推荐目录结构

```text
sca-workspace/
├── DependencyCheck/
│   ├── cli/
│   ├── core/
│   └── practice/
├── dependency-check-data/
├── scan-input/
│   ├── single-jar/
│   └── runtime-dependencies/
├── reports/
│   ├── baseline/
│   └── combined/
└── private-config/
```

各目录职责：

| Directory | Purpose |
|---|---|
| DependencyCheck | 软件源码及构建产物 |
| dependency-check-data | 本地漏洞数据库及相关缓存 |
| scan-input | 实际扫描文件 |
| reports | 扫描报告及分析结果 |
| private-config | 本地凭据配置，不应提交Git |

### 6.2 初始化PowerShell变量

以下示例假设工作目录为D:\sca-workspace。

```powershell
$workspace = "D:\sca-workspace"

$dc = "$workspace\DependencyCheck"

$cli = "$dc\cli\target\release\bin\dependency-check.bat"

$data = "$workspace\dependency-check-data"

$input = "$workspace\scan-input"

$reports = "$workspace\reports"

New-Item -ItemType Directory -Force `
$data, $input, $reports | Out-Null
```

如果使用官方发布的软件包，应将$cli修改为对应bin目录中的dependency-check.bat路径。

验证CLI路径：

```powershell
Test-Path $cli

& $cli --version
```

后续命令默认使用上述变量。

如果重新打开PowerShell，需要重新执行本节变量初始化命令。

---

## 7. NVD漏洞数据库初始化（Database Initialization）

### 7.1 NVD数据库介绍

Dependency-Check使用NVD漏洞数据进行已知漏洞匹配，并在本地维护相关数据文件。

首次初始化通常需要下载大量数据，具体时间取决于网络状态、API限制及数据库规模。

建议在正式开展扫描实验前独立完成数据库初始化。

### 7.2 获取NVD API Key

访问NVD官方页面：

https://nvd.nist.gov/developers/request-an-api-key

按照页面要求申请API Key。

NVD API Key属于认证凭据，不应保存至公开Markdown、Git仓库或实验报告。

### 7.3 配置本地认证文件

建立一个位于Git仓库之外的本地配置目录：

```powershell
$configDir = "$workspace\private-config"

New-Item -ItemType Directory -Force `
$configDir | Out-Null

$configFile = "$configDir\dependency-check.properties"

notepad $configFile
```

在本地配置文件中填写：

```properties
nvd.api.key=YOUR_NVD_API_KEY
```

将占位符替换为实际API Key。

配置文件应限制访问权限，并且不得提交至公开仓库。

具体属性名称应以实际版本的dependencycheck.properties配置及官方文档为准。

### 7.4 执行数据库初始化

```powershell
& $cli `
    --updateonly `
    --data "$data" `
    --propertyfile "$configFile" `
    --log "$reports\database-update.log"

$updateExitCode = $LASTEXITCODE

"Update Exit Code: $updateExitCode"
```

参数说明：

| Parameter | Description |
|---|---|
| --updateonly | 仅更新漏洞数据，不执行目标项目扫描 |
| --data | 指定本地漏洞数据库目录 |
| --propertyfile | 读取本地配置文件 |
| --log | 保存运行日志 |

### 7.5 验证数据库初始化

```powershell
Get-ChildItem $data |
Select-Object Name, Length, LastWriteTime
```

本实验使用的H2数据库文件包括：

```text
odc.mv.db
```

数据库文件名称可能随软件版本发生变化。

数据库文件存在并不代表初始化成功，还需要结合退出码、日志及后续扫描结果进行判断。

### 7.6 更新模式

正式使用时，可以定期执行数据库更新。

进行多组对照实验时，建议在首次更新完成后使用：

```text
--noupdate
```

该参数用于避免扫描过程中执行常规数据更新，从而尽量保持不同扫描组的漏洞数据库状态一致。

需要注意，--noupdate并不会禁止所有外部网络请求，部分分析器仍然可能访问在线服务。

---

## 8. 基础漏洞扫描（Quick Start）

### 8.1 准备扫描文件

创建单JAR扫描目录：

```powershell
$singleJar = "$input\single-jar"

New-Item -ItemType Directory -Force `
$singleJar | Out-Null
```

将需要扫描的JAR文件放入该目录。

JAR文件应来自可信来源，例如：

- 项目构建产物。
- Maven Central。
- Gradle或Maven实际解析的依赖文件。

检查输入文件：

```powershell
Get-ChildItem $singleJar -Filter "*.jar" -File |
Select-Object Name, Length
```

### 8.2 执行基础NVD扫描

```powershell
$baseline = "$reports\baseline"

New-Item -ItemType Directory -Force `
$baseline | Out-Null

& $cli `
    --project "Single JAR Scan" `
    --scan "$singleJar" `
    --data "$data" `
    --noupdate `
    --disableOssIndex `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "$baseline" `
    --log "$baseline\scan.log"

$scanExitCode = $LASTEXITCODE

"Scan Exit Code: $scanExitCode"
```

### 8.3 常用扫描参数

| Parameter | Function |
|---|---|
| --project | 设置报告中的项目名称 |
| --scan | 指定扫描文件或目录 |
| --data | 指定漏洞数据库及相关数据目录 |
| --noupdate | 跳过常规漏洞数据更新 |
| --disableOssIndex | 禁用OSS Index分析器 |
| --format HTML | 生成HTML报告 |
| --format JSON | 生成JSON报告 |
| --prettyPrint | 使支持的报告格式更易阅读 |
| --out | 指定报告输出目录 |
| --log | 指定日志输出文件 |

本指南将禁用OSS Index的正式基准扫描简称为NVD Baseline，但其他默认启用的分析器仍可能参与组件识别或漏洞检测，应以实际报告的Source字段为准。

### 8.4 查看输出结果

```powershell
Get-ChildItem $baseline |
Select-Object Name, Length
```

预期包含：

```text
dependency-check-report.html
dependency-check-report.json
scan.log
```

打开HTML报告：

```powershell
Invoke-Item "$baseline\dependency-check-report.html"
```

### 8.5 扫描成功判断

应同时检查：

- 扫描退出码。
- HTML及JSON报告是否存在。
- 报告文件是否为空。
- 日志是否存在ERROR。
- 目标组件是否被识别。
- 漏洞数据源是否正常参与分析。

不能仅根据报告文件存在判断扫描成功，因为异常扫描也可能生成部分报告。

---

## 9. Maven工程扫描（Maven Project Analysis）

### 9.1 基本原理

Dependency-Check CLI主要扫描实际输入的软件文件及支持的清单。

对于Java Maven工程，建议通过Maven解析完整运行时依赖，再将实际依赖JAR作为扫描对象。

### 9.2 进入目标工程

```powershell
cd "D:\path\to\maven-project"
```

确认构建文件及Maven Wrapper：

```powershell
Test-Path ".\pom.xml"

Test-Path ".\mvnw.cmd"
```

以下示例假设目标工程包含Maven Wrapper。

如果没有Wrapper，则需要使用已配置的Maven命令mvn。

### 9.3 生成依赖列表

```powershell
.\mvnw.cmd dependency:list `
    "-DincludeScope=runtime" `
    "-DoutputFile=$reports\dependency-list.txt"
```

该操作用于获得Maven实际解析的运行时依赖列表。

### 9.4 生成依赖树

```powershell
.\mvnw.cmd dependency:tree `
    "-DoutputFile=$reports\dependency-tree.txt"
```

依赖树用于分析：

- 直接依赖。
- 传递依赖。
- 依赖层级。
- 父级依赖。
- 组件依赖路径。
- 版本冲突及解析结果。

根据需要生成详细依赖树：

```powershell
.\mvnw.cmd dependency:tree `
    "-Dverbose=true" `
    "-DoutputFile=$reports\dependency-tree-verbose.txt"
```

### 9.5 收集完整运行时依赖

```powershell
.\mvnw.cmd dependency:copy-dependencies `
    "-DincludeScope=runtime" `
    "-DexcludeTransitive=false" `
    "-DoutputDirectory=target/all-dependencies"
```

完整运行时依赖将被复制至：

```text
target/all-dependencies/
```

检查实际JAR数量：

```powershell
@(
    Get-ChildItem ".\target\all-dependencies" `
    -Filter "*.jar" -File
).Count
```

### 9.6 收集直接依赖

```powershell
.\mvnw.cmd dependency:copy-dependencies `
    "-DincludeScope=runtime" `
    "-DexcludeTransitive=true" `
    "-DoutputDirectory=target/direct-dependencies"
```

直接运行时依赖将被复制至：

```text
target/direct-dependencies/
```

建议使用独立或干净的输出目录，避免历史依赖文件残留影响统计结果。

### 9.7 执行完整依赖扫描

```powershell
$fullDependencies = (
    Resolve-Path ".\target\all-dependencies"
).Path

$fullReport = "$reports\maven-full"

New-Item -ItemType Directory -Force `
$fullReport | Out-Null

& $cli `
    --project "Maven Full Runtime Dependencies" `
    --scan "$fullDependencies" `
    --data "$data" `
    --noupdate `
    --disableOssIndex `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "$fullReport" `
    --log "$fullReport\scan.log"

"Exit Code: $LASTEXITCODE"
```

如需扫描直接依赖，将--scan替换为direct-dependencies目录，并使用新的报告输出路径。

### 9.8 Maven实验参考

本项目使用Spring PetClinic作为Maven测试工程。

详细依赖收集、扫描范围及漏洞对照结果参见：

[Spring PetClinic SCA Experiment](spring-petclinic-sca-experiment.md)

---

## 10. Gradle工程扫描（Gradle Project Analysis）

### 10.1 环境检查

进入目标Gradle工程：

```powershell
cd "D:\path\to\gradle-project"
```

检查Gradle Wrapper：

```powershell
Test-Path ".\gradlew.bat"

.\gradlew.bat --version
```

不同Gradle版本支持的Java版本不同。

如果历史工程无法使用当前JDK启动，需要检查Gradle与Java的兼容关系。

### 10.2 生成运行时依赖树

```powershell
.\gradlew.bat dependencies `
    --configuration runtimeClasspath `
    --console=plain `
    --no-daemon |
Tee-Object "$reports\gradle-dependency-tree.txt"
```

runtimeClasspath通常用于表示Java应用运行时使用的依赖配置。

部分工程可能使用其他配置名称，需要根据实际构建脚本调整。

### 10.3 收集实际运行时依赖

Gradle的dependencies任务主要用于展示依赖关系，并不会自动将所有JAR复制至指定目录。

本项目针对历史Gradle工程编写了外部Gradle Init Script，在不主动修改原始build.gradle的情况下收集依赖。

辅助脚本：

[collect-gradle-dependencies.gradle](../scripts/collect-gradle-dependencies.gradle)

执行：

```powershell
.\gradlew.bat `
    -I "$dc\practice\scripts\collect-gradle-dependencies.gradle" `
    collectScaDependencies `
    --console=plain `
    --no-daemon
```

该脚本在Experiment-04中的输出目录为：

```text
build/all-dependencies/
build/direct-dependencies/
```

检查依赖收集结果：

```powershell
Get-ChildItem ".\build\all-dependencies" `
    -Filter "*.jar" -File |
Select-Object Name, Length
```

该辅助脚本已用于Gradle 5.3.1实验工程，但未验证全部Gradle版本及多项目构建场景的通用兼容性。

### 10.4 执行Gradle依赖扫描

```powershell
$gradleDependencies = (
    Resolve-Path ".\build\all-dependencies"
).Path

$gradleReport = "$reports\gradle-full"

New-Item -ItemType Directory -Force `
$gradleReport | Out-Null

& $cli `
    --project "Gradle Full Runtime Dependencies" `
    --scan "$gradleDependencies" `
    --data "$data" `
    --noupdate `
    --disableOssIndex `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "$gradleReport" `
    --log "$gradleReport\scan.log"

"Exit Code: $LASTEXITCODE"
```

执行Dependency-Check之前，应确保当前Java环境符合CLI运行要求，而不是继续使用仅适用于历史Gradle工程的JDK 8。

### 10.5 Gradle实验参考

本项目使用Damn Vulnerable Spring Boot App作为Gradle测试工程。

详细实验过程参见：

[Damn Vulnerable Spring Boot App SCA Experiment](damn-vulnerable-spring-boot-app-sca-experiment.md)

---

## 11. OSS Index联合扫描（Multi-source Analysis）

### 11.1 OSS Index介绍

OSS Index提供软件组件相关的漏洞查询能力。

结合NVD及OSS Index，可以获得不同漏洞数据源提供的检测结果。

当前Sonatype服务已向Guide迁移，因此应根据实际Dependency-Check版本及Sonatype官方说明配置兼容接口和认证方式。

### 11.2 获取认证凭据

访问：

https://guide.sonatype.com/

根据账户及服务权限申请Personal Access Token（PAT）。

不要将实际Token填写在公开文档、源代码或Git提交记录中。

### 11.3 配置认证文件

在之前建立的本地配置文件中补充：

```properties
analyzer.ossindex.password=YOUR_SONATYPE_GUIDE_PAT
```

请使用实际获取的完整Token替换占位符。

本指南针对支持Sonatype Guide PAT的Dependency-Check实验版本。历史版本可能需要不同认证参数，不能直接假定兼容。

### 11.4 执行联合扫描

以下示例扫描Maven完整运行时依赖。

```powershell
$combined = "$reports\combined"

New-Item -ItemType Directory -Force `
$combined | Out-Null

& $cli `
    --project "NVD and OSS Index Scan" `
    --scan "$fullDependencies" `
    --data "$data" `
    --noupdate `
    --propertyfile "$configFile" `
    --ossIndexUrl "https://api.guide.sonatype.com" `
    --ossIndexRemoteErrorWarnOnly false `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "$combined" `
    --log "$combined\scan.log"

"Exit Code: $LASTEXITCODE"
```

注意事项：

- 联合扫描不能同时设置--disableOssIndex。
- 必须确认认证凭据有效。
- OSS Index查询受账户权限、额度及外部服务状态影响。
- 即使使用--noupdate，OSS Index仍然可能发起在线查询。
- 不应通过忽略认证异常来认定多数据源检测验证成功。

### 11.5 验证OSS Index分析器

检查相关运行日志：

```powershell
Select-String `
    -Path "$combined\scan.log" `
    -Pattern "OSS Index Analyzer|Analysis Complete"
```

进一步读取JSON报告：

```powershell
$report = Get-Content `
    "$combined\dependency-check-report.json" `
    -Encoding UTF8 -Raw |
ConvertFrom-Json

$report.dependencies.vulnerabilities |
Where-Object {$_} |
Group-Object source |
Select-Object Name, Count
```

本实验观察到的来源字段包括：

```text
NVD
OSSINDEX
```

存在OSSINDEX漏洞记录可以证明报告中包含对应来源的漏洞结果。

如果没有OSSINDEX记录，应结合分析器日志、认证状态及实际组件查询结果进行判断，不能直接认定分析器失败。

---

## 12. 多模块工程扫描（Multi-module Analysis）

### 12.1 多模块工程特点

大型Maven工程通常由根工程、聚合模块、内部组件及应用模块组成。

```text
parent-project/
├── pom.xml
├── module-a/
│   └── pom.xml
├── module-b/
│   └── pom.xml
└── module-c/
    └── pom.xml
```

同一个第三方组件可能同时被多个模块引用。

因此，多模块扫描不仅需要识别软件组件，还需要保留组件与所属模块之间的关系。

### 12.2 检查模块声明

读取根工程POM：

```powershell
[xml]$pom = Get-Content ".\pom.xml" -Raw

$pom.project.modules.module
```

查找所有POM文件：

```powershell
Get-ChildItem . `
    -Recurse -Filter "pom.xml" -File |
Select-Object FullName
```

需要注意，目录中的全部POM文件不一定都属于默认Maven聚合构建范围。

还需要检查：

- 根POM及子模块声明。
- Maven Profile。
- 内部模块依赖。
- 模块Packaging类型。
- 实际Reactor构建顺序。

### 12.3 推荐扫描流程

```mermaid
flowchart TD
    A[Root Maven Project] --> B[递归识别模块]
    B --> C[收集各模块依赖]
    C --> D[建立模块与组件映射]
    D --> E[各模块独立扫描]
    D --> F[项目聚合扫描]
    E --> G[结果对照]
    F --> G
    G --> H[跨模块漏洞归属及去重]
```

对于CLI方式，需要通过构建工具额外保存模块归属信息。

不能假设CLI扫描整个依赖目录后，能够自动还原完整的Maven模块及依赖树关系。

### 12.4 跨模块组件标识

建议保留以下字段：

| Field | Description |
|---|---|
| Module | 所属项目模块 |
| GroupId | Maven组件组织标识 |
| ArtifactId | Maven组件名称 |
| Version | 实际解析版本 |
| SHA256 | 文件内容标识 |
| PURL | 软件包标识 |
| DependencyPath | 组件依赖路径 |
| CVE | 漏洞编号 |
| Source | 漏洞数据来源 |

本项目选取Spring Cloud Alibaba 2023.0.1.2作为多模块适配测试工程。

当前已完成工程结构识别，完整依赖收集、正式扫描及跨模块验证仍处于后续实验阶段。

本章节属于多模块扫描方法说明，不代表完整功能已经验收通过。

---

## 13. 扫描报告说明（Report Interpretation）

### 13.1 HTML报告

HTML报告主要面向人工阅读。

通常包含：

- 项目信息。
- 扫描组件信息。
- 漏洞统计。
- 漏洞严重程度。
- 组件身份信息。
- CVE及漏洞描述。
- 漏洞参考链接。
- 相关组件信息。

打开报告：

```powershell
Invoke-Item "$combined\dependency-check-report.html"
```

### 13.2 JSON报告

JSON报告适用于程序解析、结构化数据处理及后续软件封装。

读取JSON：

```powershell
$report = Get-Content `
    "$combined\dependency-check-report.json" `
    -Encoding UTF8 -Raw |
ConvertFrom-Json
```

查看软件版本及数据源信息：

```powershell
$report.scanInfo
```

查看项目基本信息：

```powershell
$report.projectInfo
```

查看组件：

```powershell
$report.dependencies |
Select-Object fileName, sha256
```

### 13.3 常见JSON字段

| Field | Description |
|---|---|
| scanInfo | 扫描环境及数据源信息 |
| projectInfo | 扫描项目基本信息 |
| dependencies | 主要组件报告记录 |
| fileName | 文件名称 |
| filePath | 文件路径 |
| sha256 | 文件SHA256哈希 |
| packages | 软件包标识信息 |
| vulnerabilityIds | 漏洞匹配相关标识，如CPE |
| evidenceCollected | 收集的组件身份识别证据 |
| relatedDependencies | 相关组件记录 |
| vulnerabilities | 漏洞记录列表 |
| name | 漏洞记录名称 |
| source | 漏洞数据来源 |
| severity | 漏洞严重程度 |

不同版本的报告结构可能不同。

特别是Related Dependencies中的软件包标识可能使用packageIds等字段，应以实际JSON结构为准。

### 13.4 查看漏洞详情

```powershell
$report.dependencies |
ForEach-Object {

    $component = $_.fileName

    foreach ($vuln in $_.vulnerabilities) {

        if ($vuln) {

            [PSCustomObject]@{
                Component = $component
                Vulnerability = $vuln.name
                Source = $vuln.source
                Severity = $vuln.severity
            }
        }
    }
} | Format-Table -AutoSize
```

### 13.5 漏洞严重程度

| Severity | Meaning |
|---|---|
| CRITICAL | 严重 |
| HIGH | 高危 |
| MEDIUM | 中危 |
| LOW | 低危 |

漏洞严重程度用于辅助风险判断。

不能仅根据严重程度确定漏洞是否能够在当前应用中实际利用，还需要结合受影响版本、组件用途及触发条件进行分析。

---

## 14. 实验数据提取与漏洞统计（Data Analysis）

### 14.1 统计组件数量

```powershell
[PSCustomObject]@{

    MainRecords = @(
        $report.dependencies |
        Where-Object {$_}
    ).Count

    VulnerableMainRecords = @(
        $report.dependencies |
        Where-Object {$_.vulnerabilities}
    ).Count

} | Format-List
```

这里统计的是报告中的主要组件记录，不一定等于实际输入JAR数量。

### 14.2 统计漏洞记录

```powershell
$vulnerabilities = @(
    $report.dependencies.vulnerabilities |
    Where-Object {$_}
)

[PSCustomObject]@{

    VulnerabilityRecords = $vulnerabilities.Count

    UniqueCVEs = @(
        $vulnerabilities.name |
        Where-Object {$_ -match "^CVE-\d{4}-\d+$"} |
        Sort-Object -Unique
    ).Count

} | Format-List
```

### 14.3 按漏洞严重程度统计

```powershell
$vulnerabilities |
Group-Object severity |
Select-Object Name, Count
```

该结果属于原始漏洞记录严重程度统计，不是项目级唯一CVE严重程度统计。

### 14.4 按漏洞来源统计

```powershell
$vulnerabilities |
Group-Object source |
Select-Object Name, Count
```

### 14.5 导出基础漏洞列表

```powershell
$records = @(

    foreach ($dep in $report.dependencies) {

        foreach ($vuln in $dep.vulnerabilities) {

            if ($vuln.name) {

                [PSCustomObject]@{
                    FileName = $dep.fileName
                    SHA256 = $dep.sha256
                    CVE = $vuln.name
                    Source = $vuln.source
                    Severity = $vuln.severity
                    PURL = $dep.packages.id -join "; "
                }
            }
        }
    }
)

$records |
Export-Csv "$combined\vulnerability-records.csv" `
    -NoTypeInformation -Encoding UTF8
```

CSV文件用于后续数据对照及分析。

### 14.6 分层漏洞去重

同一个CVE可能出现在不同组件或不同数据源的报告结果中。

建议区分以下统计口径：

| Deduplication Level | Unique Key |
|---|---|
| Project-level | CVE |
| Component-level | GAV + CVE |
| Source-level | GAV + CVE + Source |
| Module-level | Module + CVE |
| Module-component-level | Module + GAV + CVE |

项目级唯一CVE提取示例：

```powershell
$uniqueCVEs = @(
    $records.CVE |
    Where-Object {$_ -match "^CVE-\d{4}-\d+$"} |
    Sort-Object -Unique
)

$uniqueCVEs.Count
```

组件级去重应优先使用经过验证的GAV，并在无法获得可靠组件身份时使用适当的备用标识。

不能仅根据ArtifactId对不同版本的组件执行去重。

项目级去重可以用于总览统计，但不应删除组件、模块及漏洞来源之间的关联。

---

## 15. 常见问题及解决方案（Troubleshooting）

### 15.1 无法识别mvn命令

现象：

```text
mvn : The term 'mvn' is not recognized
```

可能原因：

- 未安装Maven。
- Maven未加入系统PATH。
- 当前PowerShell未加载更新后的环境变量。

处理方案：

优先使用项目自带的Maven Wrapper：

```powershell
.\mvnw.cmd -version
```

如果项目未提供Wrapper，则需要安装并配置Maven。

### 15.2 Java版本不兼容

现象：

- Maven或Gradle构建失败。
- UnsupportedClassVersionError。
- Gradle无法正常启动。
- Dependency-Check无法运行。

处理方案：

```powershell
java -version

$env:JAVA_HOME

Get-Command java
```

确认当前Java版本及实际可执行程序路径。

根据目标构建工具及Dependency-Check的版本要求切换Java环境。

### 15.3 Maven构建测试失败

本实验曾遇到Yarn相关测试失败、RetireJS网络异常及其他测试错误。

如果当前目标仅为生成基础CLI运行产物，可以暂时执行：

```powershell
.\mvnw.cmd install `
    "-DskipTests=true" `
    "-DskipITs=true"
```

该方法属于基础构建阶段的临时处理，不代表自动化测试问题已经解决。

如果用于正式发布，应进一步分析并完成必要测试。

### 15.4 NVD数据库初始化缓慢

可能原因：

- 首次初始化需要下载较多数据。
- 网络连接不稳定。
- NVD API请求限制。
- API Key配置异常。
- 本地数据库更新失败。

处理方案：

- 确认网络连接。
- 检查NVD API Key是否有效。
- 查看数据库更新日志。
- 避免多个扫描任务同时更新同一个数据库。
- 数据库成功初始化后再开展正式扫描。

对照实验中可以使用--noupdate减少重复更新，但需要定期更新数据库以保持数据时效性。

### 15.5 Maven Central Analyzer查询超时

现象：

```text
Read timed out
```

可能影响：

- 无法获取完整组件身份信息。
- PURL或Evidence缺失。
- CPE识别结果发生变化。
- 漏洞匹配结果发生变化。
- 扫描异常退出。

处理方案：

首先检查网络及Maven Central访问状态。

如果运行环境具有已配置的HTTP代理，可以根据实际地址使用：

```powershell
--proxyserver "PROXY_HOST" `
--proxyport "PROXY_PORT"
```

例如：

```powershell
--proxyserver 127.0.0.1 `
--proxyport 7897
```

以上地址和端口仅作为本地代理配置示例，不是Dependency-Check的默认代理设置。

修复连接后建议重新执行扫描，并比较异常报告与正常报告的组件识别结果。

不要直接将异常退出产生的报告作为正式实验基准。

### 15.6 OSS Index无法正常启用

可能原因：

- 未配置认证凭据。
- Token无效或已过期。
- 外部服务接口发生变化。
- 查询额度不足。
- 当前软件版本不支持相关认证方式。
- 网络请求失败。

处理方案：

- 检查Sonatype Guide账户及Token。
- 检查OSS Index服务URL。
- 检查当前Dependency-Check版本支持的参数。
- 检查日志及扫描退出码。
- 使用独立报告目录重新执行验证。

不要在终端截图、公开日志或实验文档中展示实际Token。

### 15.7 已知漏洞未被检测

可能原因：

- 漏洞实际不适用于目标JAR。
- 目标组件版本不在受影响范围内。
- CPE匹配存在差异。
- 软件包身份识别不完整。
- 当前漏洞数据库未包含对应记录。
- 相关分析器未正常工作。
- 漏洞被抑制规则排除。

处理方案：

1. 确认目标组件GAV及SHA256。
2. 查询官方漏洞公告及受影响版本。
3. 检查报告中的CPE和PURL。
4. 检查组件Evidence。
5. 检查漏洞数据源及数据库时间。
6. 检查分析器及抑制配置。

在未确认实际漏洞适用性之前，不应直接将未检出的结果分类为False Negative。

### 15.8 扫描报告中的漏洞数量增加

启用OSS Index后，除了新增其他来源的漏洞记录，还可能观察到NVD漏洞记录数量发生变化。

这可能伴随Main与Related组件归并关系变化。

建议分别比较：

- 项目级唯一CVE数量。
- 组件级漏洞键数量。
- 数据源级漏洞键数量。
- Main与Related组件结构。
- 实际输入组件数量。

不能仅根据漏洞记录总数判断新增了多少独立漏洞。

### 15.9 实际JAR数量与报告组件数量不同

Dependency-Check报告可能包含：

- 主要组件记录。
- Related Dependencies。
- 归档文件中识别出的组件。
- 分析过程中产生的其他报告记录。

因此，输入JAR数量与报告dependencies数组长度不一定完全一致。

建议结合文件名称、SHA256、GAV、PURL及Related Dependencies进行对照。

### 15.10 日志检查

检查错误及警告：

```powershell
Select-String `
    -Path "$combined\scan.log" `
    -Pattern "\bERROR\b|\bWARN\b"
```

日志可能包含绝对路径、网络配置及敏感信息。

公开分享前应进行脱敏处理，不应直接上传完整未经审核的日志。

### 15.11 不同Dependency-Check版本的兼容性

本实验使用13.0.1-SNAPSHOT版本。

对于历史版本，例如Core 9.0.0，需要重新确认：

- Java运行环境。
- Java Core API。
- NVD数据更新接口。
- OSS Index认证方式。
- 本地H2数据库结构。
- 报告JSON字段。
- 分析器配置。

不同版本应使用独立数据库目录，避免直接复用未经兼容性验证的H2数据库文件。

---

## 16. 实际实验案例（Experimental References）

### 16.1 Spring PetClinic

| Metric | Result |
|---|---:|
| Build Tool | Maven |
| Runtime Dependencies | 88 |
| Direct Dependencies | 14 |
| Transitive Dependencies | 74 |
| Direct-only Unique CVEs | 9 |
| Full Runtime NVD Unique CVEs | 109 |
| OSS Index Additional CVEs | 66 |
| Combined Unique CVEs | 175 |
| Combined Vulnerability Records | 485 |

实验目的：

- Maven工程基础适配。
- 依赖识别及依赖树对照。
- 完整运行时依赖扫描。
- 多数据源检测。
- 漏洞匹配及去重研究。

详细报告：

[Experiment-03 — Spring PetClinic](spring-petclinic-sca-experiment.md)

### 16.2 Damn Vulnerable Spring Boot App

| Metric | Result |
|---|---:|
| Build Tool | Gradle |
| Runtime Dependencies | 44 |
| Direct Dependencies | 7 |
| Transitive Dependencies | 37 |
| Direct-only Unique CVEs | 20 |
| Full Runtime NVD Unique CVEs | 181 |
| OSS Index Additional CVEs | 56 |
| Combined Unique CVEs | 237 |
| Combined Vulnerability Records | 468 |

实验目的：

- 历史Gradle工程适配。
- Central Analyzer异常研究。
- 组件身份识别差异分析。
- 潜在误报验证。
- 多数据源检测及漏洞去重。

详细报告：

[Experiment-04 — Damn Vulnerable Spring Boot App](damn-vulnerable-spring-boot-app-sca-experiment.md)

### 16.3 Spring Cloud Alibaba

| Metric | Result |
|---|---|
| Version | 2023.0.1.2 |
| Build Tool | Maven |
| Tracked POM Files | 73 |
| Discovered Project Records | 71 |
| JAR Packaging Projects | 62 |
| POM Packaging Projects | 9 |
| Maximum Module Depth | 3 |
| Status | Preparation in Progress |

实验目标：

- 阿里开源技术栈适配。
- 完整多模块依赖收集。
- 各模块独立扫描及聚合扫描。
- 跨模块共享依赖分析。
- 漏洞模块归属及跨模块去重。

正式扫描结果尚未完成。

上述实验数据均来自指定测试工程、软件版本及扫描配置，不能直接视为软件整体检测准确率。

---

## 17. 安全使用规范（Security Considerations）

使用Dependency-Check时，应遵守以下安全原则：

1. 不公开NVD API Key。
2. 不公开Sonatype Guide PAT。
3. 不将包含认证凭据的配置文件提交Git。
4. 不直接上传未经审核的扫描日志。
5. 不公开未经授权的企业内部组件信息。
6. 不使用来源不明的JAR文件。
7. 不直接执行用于漏洞测试的第三方程序。
8. 不将扫描结果中的所有漏洞视为已确认漏洞。
9. 不随意添加漏洞抑制规则以减少报告数量。
10. 不将不同版本的漏洞数据库直接混合使用。
11. 定期更新漏洞数据库并记录更新时间。
12. 保存实际软件版本、Git Commit、扫描参数及输入组件身份。

建议将认证配置存放在Git仓库之外，并限制文件访问权限。

Git忽略规则示例：

```gitignore
private-config/
*.secret
.env
.env.local
```

Git忽略规则无法自动移除已经提交的敏感信息。

如果发现认证凭据已经泄露，应及时撤销并更换凭据。

---

## 18. 首次使用验收清单（User Acceptance Checklist）

### 环境及安装

- [ ] 已安装兼容的Java环境。
- [ ] 已安装Git。
- [ ] Maven或Maven Wrapper能够运行。
- [ ] 已获取Dependency-Check软件。
- [ ] CLI版本验证成功。

### 漏洞数据库

- [ ] 已配置必要的NVD认证信息。
- [ ] 已完成漏洞数据库初始化。
- [ ] 已检查数据库更新日志及退出码。

### 基础扫描

- [ ] 已准备实际扫描文件。
- [ ] 已成功执行单JAR或工程依赖扫描。
- [ ] 已获得HTML报告。
- [ ] 已获得JSON报告。
- [ ] 已检查扫描日志及退出码。

### 多数据源扫描

- [ ] 已配置Sonatype Guide认证。
- [ ] 已启用OSS Index分析器。
- [ ] 已确认分析器实际运行状态。
- [ ] 已完成多数据源报告查看。

### 报告分析

- [ ] 能够查看组件身份信息。
- [ ] 能够查看CVE及严重程度。
- [ ] 能够区分原始漏洞记录及唯一CVE。
- [ ] 能够理解直接依赖与传递依赖。
- [ ] 能够识别Main与Related组件关系。

### 安全检查

- [ ] 未在公开文件中保存认证凭据。
- [ ] 已检查报告及日志中的敏感信息。
- [ ] 已记录实际扫描范围及软件版本。

---

## 19. 当前版本及功能限制（Limitations）

1. 本指南主要基于Windows及PowerShell环境。
2. 实验主要针对Java Maven及Gradle工程。
3. 尚未验证所有语言及软件生态的分析器。
4. 尚未完成全部多模块工程扫描实验。
5. 尚未完整验证Dependency-Check Core 9.0.0集成方式。
6. 不同软件版本的命令参数及配置可能存在差异。
7. 漏洞扫描结果可能包含误报及漏报。
8. 组件匹配成功不代表对应漏洞一定能够被发现。
9. 漏洞版本匹配不代表实际运行环境中一定能够利用该漏洞。
10. 本指南中的部分通用操作仍需在使用者的实际环境中进行验证。

---

## 20. 参考资料（References）

### Dependency-Check官方资料

- [GitHub Repository](https://github.com/dependency-check/DependencyCheck)
- [Official Documentation](https://dependency-check.github.io/DependencyCheck/)
- [Official Releases](https://github.com/dependency-check/DependencyCheck/releases)
- [Command Line Arguments](https://dependency-check.github.io/DependencyCheck/dependency-check-cli/arguments.html)
- [OSS Index Analyzer](https://dependency-check.github.io/DependencyCheck/analyzers/oss-index-analyzer.html)
- [Configuration Properties](https://github.com/dependency-check/DependencyCheck/blob/main/core/src/main/resources/dependencycheck.properties)

### 漏洞数据库及认证资料

- [National Vulnerability Database](https://nvd.nist.gov/)
- [NVD API Key](https://nvd.nist.gov/developers/request-an-api-key)
- [Sonatype Guide](https://guide.sonatype.com/)
- [Sonatype Guide Integration](https://help.sonatype.com/en/integrate-build-tools-with-sonatype-guide.html)

### 构建工具资料

- [Apache Maven](https://maven.apache.org/)
- [Gradle Documentation](https://docs.gradle.org/)
- [Eclipse Adoptium](https://adoptium.net/)

### 项目内部资料

- [项目总览](../README.md)
- [Spring PetClinic实验报告](spring-petclinic-sca-experiment.md)
- [Damn Vulnerable Spring Boot App实验报告](damn-vulnerable-spring-boot-app-sca-experiment.md)

---

**Document Status:** Initial User Guide

**Document Version:** v1.0

**Last Updated:** 2026.12.11