# Damn Vulnerable Spring Boot App — SCA Experiment Report

## Experiment Information

| Item | Description |
|---|---|
| Experiment ID | Experiment-04 |
| Project | Damn Vulnerable Spring Boot App |
| Repository | https://github.com/kiview/damn-vulnerable-spring-boot-app |
| Git Commit | c95c4f5c3ff9304356b7a53f83f0eaa973e76a87 |
| Commit Date | 2019-08-21 |
| Project Version | 0.0.1-SNAPSHOT |
| Build Tool | Gradle 5.3.1 |
| Spring Boot Version | 1.5.13.RELEASE |
| Java Source Compatibility | Java 8 |
| Dependency-Check Version | 13.0.1-SNAPSHOT |
| Vulnerability Sources | NVD、Sonatype OSSINDEX |
| Experiment Date | 2026-12-10 |
| Operating System | Windows |
| Automation Tools | PowerShell、Gradle Init Script |

---

# Step 1：项目准备与依赖收集（Project Preparation and Dependency Collection）

## 1.1 实验目的

基于真实开源 Gradle 工程，验证 Dependency-Check 对不同构建工具管理的 Java 组件进行软件成分分析的能力。

本实验复用 Experiment-03（Spring PetClinic）的实验流程，同时增加 Gradle 依赖收集及标准化处理能力。

重点目标包括：

- 固定测试工程版本。
- 保留项目原始依赖配置。
- 解决旧版 Gradle 与 Java 运行环境的兼容性问题。
- 收集完整运行时依赖及直接依赖。
- 获取 Gradle 实际解析的组件 GAV。
- 建立 SHA256 文件身份基准。
- 生成统一格式的依赖基准 CSV。
- 为后续漏洞扫描及对照实验提供输入。

## 1.2 测试工程选择依据

Damn Vulnerable Spring Boot App 是面向安全测试的 Spring Boot 应用。

与 Experiment-03 不同，本工程使用 Gradle 管理依赖，并在原始构建配置中包含具有明确测试目的的组件。

| Component | Declared Version | Test Purpose |
|---|---|---|
| commons-collections | 3.2 | 已知漏洞匹配测试 |
| mysql-connector-java | 8.0.8-dmr | 历史误报验证 |
| falsePositives.xml | N/A | 历史漏洞抑制规则参考 |

原作者在 build.gradle 中使用 CVE 和 FP 注释标记了部分测试依赖。

这些注释仅作为后续实验线索，不直接作为当前漏洞匹配正确性的判断依据。

本实验不启动应用服务，也不执行漏洞利用测试。

## 1.3 项目环境准备

### 1.3.1 项目克隆

从原始 GitHub 仓库克隆测试工程，并记录 Git Commit：

c95c4f5c3ff9304356b7a53f83f0eaa973e76a87

通过固定工程版本保证实验具有可追溯性。

### 1.3.2 Java 兼容性问题

原有 Dependency-Check 实验环境使用 JDK 25。

由于本工程使用 Gradle 5.3.1，需要使用兼容的旧版 Java 运行环境。

实验采用 JDK 8 运行 Gradle，并计划在依赖收集结束后恢复 JDK 25，用于执行 Dependency-Check。

该方案不需要升级原始 Gradle Wrapper 或项目依赖版本。

### 1.3.3 Gradle 下载问题

首次执行 Gradle Wrapper 时出现：

java.net.ConnectException: Connection timed out

错误发生于 Gradle 5.3.1 安装包下载阶段。

经过网络问题排查及处理后，Gradle 成功运行。

具体网络故障根因未独立确认。

## 1.4 Gradle 依赖收集方法

### 1.4.1 运行时依赖树

使用 Gradle dependencies 任务获取 runtimeClasspath 配置下的依赖树。

执行命令：

`gradlew.bat dependencies --configuration runtimeClasspath --console=plain --no-daemon`

输出保存至：

`dependency-tree.txt`

实际执行结果：

BUILD SUCCESSFUL in 51s

日志检查未发现 FAILED 或 BUILD FAILED 记录。

### 1.4.2 外部 Gradle Init Script

为避免修改原始 build.gradle，使用外部 Gradle Init Script：

`collect-gradle-dependencies.gradle`

该脚本通过 Gradle 的 resolvedConfiguration 获取实际解析结果。

主要使用：

- resolvedArtifacts：获取完整运行时依赖文件。
- firstLevelModuleDependencies：获取第一层直接依赖。
- moduleVersion.id：获取组件 GroupId、ArtifactId 和 Version。

随后将实际 JAR 文件分别复制至：

- build/all-dependencies/
- build/direct-dependencies/

该方法将 Maven 与 Gradle 的依赖收集流程统一到相同的数据结构，为后续 PowerShell 分析脚本复用提供基础。

### 1.4.3 依赖收集结果

Gradle 实际执行日志：

TOTAL_JARS=44

DIRECT_JARS=7

TRANSITIVE_JARS=37

BUILD SUCCESSFUL in 23s

依赖收集任务成功完成。

## 1.5 实际依赖统计

| Metric | Count |
|---|---:|
| Total Runtime Dependencies | 44 |
| Direct Dependencies | 7 |
| Transitive-only Dependencies | 37 |
| Unique SHA256 | 44 |
| Unique GAV | 44 |

直接依赖占比：

7 / 44 = 15.91%

纯传递依赖占比：

37 / 44 = 84.09%

全部44个运行时依赖具有不同的 SHA256 和 GAV。

本次依赖基准中未发现重复的文件哈希或组件坐标。

## 1.6 重点测试组件确认

| FileName | Version | SizeBytes | Status |
|---|---|---:|---|
| commons-collections-3.2.jar | 3.2 | 571259 | PASS |
| mysql-connector-java-8.0.8-dmr.jar | 8.0.8-dmr | 2010498 | PASS |

上述两个重点测试组件已经成功解析并收集。

后续漏洞匹配验证阶段将结合实际扫描结果及权威漏洞公告进行检查。

当前阶段仅确认文件存在及版本信息，不对漏洞真实性或误报情况提前作出判断。

## 1.7 标准化依赖基准

从 Gradle 依赖收集日志中提取结构化组件信息，并通过 PowerShell 计算 SHA256。

统一依赖基准包含以下字段：

| Field | Description |
|---|---|
| FileName | 实际JAR文件名称 |
| DependencyType | Direct或Transitive-only |
| Size | 文件大小 |
| SHA256 | 文件身份哈希 |
| GroupId | Maven GroupId |
| ArtifactId | Maven ArtifactId |
| Version | Gradle实际解析版本 |
| ExpectedPURL | 根据组件坐标构建的预期PURL |

GAV 信息直接来源于 Gradle 解析结果，而非根据文件名称推测。

ExpectedPURL 为基于 GAV 构建的预期标识，尚未与 Dependency-Check 实际报告进行对照。

## 1.8 数据完整性验证

### 1.8.1 CSV数量及唯一性

| Check Item | Actual Result | Status |
|---|---:|---|
| TotalDependencies | 44 | PASS |
| DirectDependencies | 7 | PASS |
| TransitiveDependencies | 37 | PASS |
| UniqueSHA256 | 44 | PASS |
| UniqueGAV | 44 | PASS |

### 1.8.2 文件集合一致性

| Check Item | Difference Count | Status |
|---|---:|---|
| AllFilesDifference | 0 | PASS |
| DirectFilesDifference | 0 | PASS |

实际收集的完整JAR文件集合与CSV基准记录一致。

实际直接依赖JAR文件集合与CSV中标记为Direct的文件集合一致。

未发现缺失或额外文件名称。

## 1.9 实验产出文件

| FileName | Exists | SizeBytes | Status |
|---|---|---:|---|
| project-version.txt | True | 86 | PASS |
| dependency-tree.txt | True | 10598 | PASS |
| dependency-collection.log | True | 9092 | PASS |
| dependency-list.txt | True | 2067 | PASS |
| dependency-files.csv | True | 10464 | PASS |
| direct-dependencies.csv | True | 1780 | PASS |
| transitive-dependencies.csv | True | 8780 | PASS |

核心产出文件检查：

7 / 7 = 100%

全部核心产出文件存在且非空。

## 1.10 与 Experiment-03 的方法对照

| Metric | Experiment-03 | Experiment-04 |
|---|---|---|
| Project | Spring PetClinic | Damn Vulnerable Spring Boot App |
| Build Tool | Maven | Gradle |
| Spring Boot | 3.3.0 | 1.5.13.RELEASE |
| Total Dependencies | 88 | 44 |
| Direct Dependencies | 14 | 7 |
| Transitive-only Dependencies | 74 | 37 |
| Transitive Dependency Ratio | 84.09% | 84.09% |
| Dependency Collection | Maven Dependency Plugin | Gradle Init Script |
| GAV Extraction | Maven Dependency List | Gradle Resolved Artifacts |
| File Identity | SHA256 | SHA256 |
| Output Format | CSV | CSV |

通过标准化依赖身份及文件信息，两个不同构建工具的测试工程能够使用统一的后续漏洞扫描及分析流程。

该结果为跨构建工具的实验流程复用提供了基础，但尚未验证所有后续脚本的跨工具兼容性。

## 1.11 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| PREP-01 | Git Repository Clone | 成功 | PASS |
| PREP-02 | Project Version Recording | Commit已记录 | PASS |
| PREP-03 | Java Compatibility | Gradle成功运行 | PASS |
| PREP-04 | Gradle Download | 下载问题已解决 | PASS |
| PREP-05 | Runtime Dependency Tree | BUILD SUCCESSFUL | PASS |
| PREP-06 | Full Dependency Collection | 44个JAR | PASS |
| PREP-07 | Direct Dependency Collection | 7个JAR | PASS |
| PREP-08 | Transitive Dependency Classification | 37个JAR | PASS |
| PREP-09 | SHA256 Uniqueness | 44个唯一哈希 | PASS |
| PREP-10 | GAV Uniqueness | 44个唯一GAV | PASS |
| PREP-11 | Full File Set Integrity | Difference=0 | PASS |
| PREP-12 | Direct File Set Integrity | Difference=0 | PASS |
| PREP-13 | Target Component Collection | 2/2 | PASS |
| PREP-14 | Output File Validation | 7/7 | PASS |
| PREP-15 | Original Source Integrity | 待确认 | PENDING |
| PREP-16 | Dependency-Check Java Environment | 待确认 | PENDING |

## 1.12 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的运行时依赖收集及数据标准化。

实验获得44个完整运行时依赖，其中7个直接依赖、37个纯传递依赖。

全部44个依赖均具有唯一的GAV及SHA256标识，实际JAR文件集合与标准化CSV记录一致。

通过外部Gradle Init Script，成功建立与Experiment-03兼容的依赖数据格式，为后续跨构建工具的SCA扫描及报告分析提供基础。

核心依赖收集及数据完整性验收：PASS。

源码状态及Dependency-Check运行环境检查：PENDING。

# Step 2：NVD 基础漏洞扫描（NVD Baseline Vulnerability Scan）

## 2.1 实验目的

使用 Dependency-Check CLI 对 Damn Vulnerable Spring Boot App 的44个完整运行时依赖进行漏洞扫描，建立 NVD 基准报告。

本阶段主要验证：

- Dependency-Check CLI 基础运行能力。
- Gradle 工程运行时依赖的扫描能力。
- Central Analyzer 组件身份识别能力。
- 本地 NVD 漏洞数据库查询能力。
- HTML 和 JSON 报告生成能力。
- 重点测试组件的漏洞检测结果。
- 网络异常及扫描重试行为。

## 2.2 实验配置

| Item | Configuration |
|---|---|
| Experiment ID | Experiment-04 |
| Dependency-Check Version | 13.0.1-SNAPSHOT |
| Build Tool | Gradle 5.3.1 |
| Input JARs | 44 |
| Scan Directory | build/all-dependencies |
| Vulnerability Source | NVD |
| Central Analyzer | Enabled |
| OSS Index Analyzer | Disabled |
| Database Update | Disabled (--noupdate) |
| Report Format | HTML、JSON |
| Project Suppression File | Not Applied |

本实验使用之前构建完成的 Dependency-Check CLI，不使用测试工程内置的旧版 Dependency-Check 插件。

不应用测试工程提供的历史漏洞抑制规则，以保留原始漏洞检测结果。

## 2.3 扫描命令

```powershell
.\cli\target\release\bin\dependency-check.bat `
--project "$projectName Full Runtime Dependencies" `
--scan "$project\build\all-dependencies" `
--data "$data" `
--noupdate `
--disableOssIndex `
--proxyserver 127.0.0.1 `
--proxyport 7897 `
--format HTML `
--format JSON `
--prettyPrint `
--out "$retryOut" `
--log "$retryOut\scan.log"
```

## 2.4 网络异常及处理过程

### 2.4.1 第一次扫描

Central Analyzer 在查询 Maven Central Search 时发生网络连接异常。

实际结果：

| Metric | Result |
|---|---:|
| ScanExitCode | 14 |
| ErrorCount | 2 |
| WarningCount | 1 |

错误信息：

Could not connect to Central search. Analysis failed; disabling Central analyzer.

扫描虽然生成漏洞报告，但由于组件识别分析器执行失败，不作为正式 NVD 基准。

### 2.4.2 第二次扫描

增加 Dependency-Check CLI 代理配置后重新扫描。

Central Analyzer 仍然出现连接异常，扫描退出码为14。

由于日志文件存在累积记录的可能性，第二次扫描日志中的错误数量不作为独立异常次数统计。

### 2.4.3 网络连接诊断

使用 curl 通过代理测试 Maven Central Search SHA1 查询接口。

实际结果：

| Check Item | Result |
|---|---|
| Local Proxy Connection | PASS |
| HTTP CONNECT Tunnel | PASS |
| HTTPS Connection | PASS |
| HTTP Request Transmission | PASS |
| API Response | Read Timeout |

请求在30秒内未收到响应数据。

实验确认 Central Search 的访问存在网络响应异常，但尚未确认具体网络故障根因。

### 2.4.4 第三次扫描

创建独立报告目录 baseline-retry-03，重新执行完整 CLI 扫描。

保留 Central Analyzer，不采用禁用分析器的降级方案。

扫描过程中曾出现 Read timed out 自动重试日志，最终成功完成。

| Metric | Result |
|---|---:|
| ScanExitCode | 0 |
| ErrorCount | 0 |
| WarningCount | 0 |

第三次扫描报告作为正式 NVD 基准实验报告。

网络恢复的具体原因未独立确认。

## 2.5 正式扫描结果

| Metric | Actual Result |
|---|---:|
| InputJars | 44 |
| MainDependencyRecords | 30 |
| VulnerableMainRecords | 17 |
| VulnerabilityRecords | 271 |
| UniqueCVEs | 181 |

Dependency-Check 的主要报告记录数量与实际输入 JAR 数量不同。

该差异可能与组件归并及报告组织方式有关，具体情况将在 Step 3 进行验证。

不能直接根据30个主要记录判断44个输入 JAR 是否全部被识别。

## 2.6 漏洞严重程度统计

| Severity | Records | Percentage |
|---|---:|---:|
| CRITICAL | 59 | 21.77% |
| HIGH | 109 | 40.22% |
| MEDIUM | 93 | 34.32% |
| LOW | 10 | 3.69% |
| Total | 271 | 100% |

CRITICAL 和 HIGH 级别漏洞记录共168条，占全部漏洞记录的61.99%。

上述统计基于原始漏洞记录，不是项目级去重后的严重程度统计。

## 2.7 漏洞数据来源

| Source | Records |
|---|---:|
| NVD | 271 |
| OSSINDEX | 0 |

正式基准报告中的全部271条漏洞记录均来源于NVD，符合本阶段的单一漏洞来源实验设计。

## 2.8 存在漏洞的主要组件

| FileName | VulnerabilityCount |
|---|---:|
| tomcat-embed-websocket-8.5.31.jar | 61 |
| tomcat-embed-core-8.5.31.jar | 60 |
| jackson-databind-2.8.11.1.jar | 59 |
| spring-web-4.3.17.RELEASE.jar | 27 |
| spring-core-4.3.17.RELEASE.jar | 26 |
| spring-boot-1.5.13.RELEASE.jar | 9 |
| snakeyaml-1.17.jar | 8 |
| h2-1.4.197.jar | 5 |
| hibernate-validator-5.3.6.Final.jar | 4 |
| mysql-connector-java-8.0.8-dmr.jar | 4 |
| logback-core-1.1.11.jar | 2 |
| groovy-2.4.15.jar | 1 |
| commons-collections-3.2.jar | 1 |
| jackson-core-2.8.11.jar | 1 |
| jackson-annotations-2.8.0.jar | 1 |
| groovy-xml-2.4.15.jar | 1 |
| groovy-all-2.4.12.jar | 1 |
| Total | 271 |

## 2.9 重点测试组件

### 2.9.1 Commons Collections

| Item | Result |
|---|---|
| Component | commons-collections |
| Version | 3.2 |
| CVE | CVE-2015-6420 |
| Source | NVD |
| Severity | CRITICAL |

该漏洞在 Central Analyzer 异常扫描及正式成功扫描中均被报告。

当前仅确认检测结果一致，具体组件及版本匹配正确性将在 Step 7 验证。

### 2.9.2 MySQL Connector

| Item | Result |
|---|---|
| Component | mysql-connector-java |
| Version | 8.0.8-dmr |
| Vulnerability Records | 4 |

正式报告包含：

| CVE | Source | Severity |
|---|---|---|
| CVE-2023-22102 | NVD | HIGH |
| CVE-2019-2692 | NVD | MEDIUM |
| CVE-2020-2934 | NVD | MEDIUM |
| CVE-2020-2875 | NVD | MEDIUM |

## 2.10 Central Analyzer 异常与正常结果对照

MySQL Connector 在第一次异常扫描中获得19条漏洞记录。

Central Analyzer 正常完成后，正式报告获得4条漏洞记录。

| Metric | Failed Baseline | Successful Baseline |
|---|---:|---:|
| MySQL Connector Records | 19 | 4 |
| Removed Records | | 15 |
| Reduction Ratio | | 78.95% |

该现象表明，两次扫描的组件识别及漏洞匹配结果存在明显差异。

Central Analyzer 提供的组件元数据可能影响后续漏洞匹配及组件归并行为。

由于两次扫描的缓存状态及网络条件未严格控制，不能将全部差异直接归因于 Central Analyzer。

减少的15条漏洞记录是否属于误报，需要进一步进行组件身份及官方公告验证。

## 2.11 扫描耗时

| Analyzer | Duration |
|---|---:|
| Central Analyzer | 345 seconds |
| Analysis Complete | 348 seconds |

Central Analyzer 耗时占比：

345 / 348 × 100% = 99.14%

本阶段观察到 Central Analyzer 是主要分析耗时来源。

Experiment-03 中同样观察到 Central Analyzer 占整体分析时间的绝大部分。

由于网络、重试及缓存状态未经严格控制，该结果不作为正式性能基准。

## 2.12 漏洞数据库信息

| Item | Value |
|---|---|
| EngineVersion | 13.0.1-SNAPSHOT |
| NVD API Last Checked | 2026-12-08T10:16:35+08 |
| NVD API Last Modified | 2026-12-08T02:06:56Z |

NVD 数据源时间戳与 Experiment-03 一致。

## 2.13 与 Experiment-03 的结果对照

| Metric | Experiment-03 | Experiment-04 |
|---|---:|---:|
| Input JARs | 88 | 44 |
| Main Records | 120 | 30 |
| Vulnerable Main Records | 10 | 17 |
| Vulnerability Records | 124 | 271 |
| Unique CVEs | 109 | 181 |
| CRITICAL | 29 | 59 |
| HIGH | 51 | 109 |
| MEDIUM | 39 | 93 |
| LOW | 5 | 10 |
| Central Duration | 529s | 345s |
| Analysis Duration | 544s | 348s |

Experiment-04 的依赖数量为 Experiment-03 的50%，但扫描报告中的唯一NVD CVE数量更高。

实验说明，实际依赖数量与报告漏洞数量并不一定呈正比例关系。

具体差异可能受到组件版本、组件类型及漏洞匹配机制等因素影响。

## 2.14 实验产出

| File | Description |
|---|---|
| dependency-check-report.html | 正式NVD扫描HTML报告 |
| dependency-check-report.json | 正式NVD扫描JSON报告 |
| scan.log | 正式扫描日志 |
| baseline-central-failed/ | 第一次异常扫描归档 |
| baseline-retry-03/ | 第三次成功扫描原始报告 |

异常扫描结果作为网络异常及组件识别差异分析的参考证据。

归档前需确认各目录及文件实际存在。

## 2.15 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| NVD-01 | CLI Execution | ExitCode=0 | PASS |
| NVD-02 | Runtime Dependency Input | 44个JAR | PASS |
| NVD-03 | Central Analyzer | 正常完成 | PASS |
| NVD-04 | NVD Vulnerability Detection | 271条记录 | PASS |
| NVD-05 | Unique CVE Extraction | 181个 | PASS |
| NVD-06 | Vulnerability Source Validation | NVD Only | PASS |
| NVD-07 | Severity Classification | 271条分类记录 | PASS |
| NVD-08 | Commons Collections Detection | CVE-2015-6420 | PASS |
| NVD-09 | MySQL Connector Detection | 4条漏洞记录 | PASS |
| NVD-10 | Error and Warning Check | 0 ERROR、0 WARN | PASS |
| NVD-11 | Database Information | 时间戳一致 | PASS |
| NVD-12 | Network Recovery | 第三次扫描成功 | PASS |
| NVD-13 | Complete JAR Identification | Step 3验证 | NOT VERIFIED |
| NVD-14 | Vulnerability Matching Accuracy | Step 7验证 | NOT VERIFIED |

## 2.16 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的完整运行时依赖 NVD 基准扫描。

正式扫描输入44个JAR，生成30个主要组件记录，其中17个主要记录关联漏洞，共获得271条漏洞记录及181个唯一CVE。

经过网络异常排查及重新扫描，Central Analyzer 成功完成分析，最终扫描退出码为0，未发现ERROR及WARN日志。

本阶段同时观察到 Central Analyzer 异常及正常执行时，MySQL Connector 的漏洞记录数量存在明显差异。

该发现为后续组件身份验证及漏洞误报分析提供了实验依据。

基础漏洞扫描验收结论：PASS。

完整组件识别及漏洞匹配正确性将在后续阶段进一步验证。

# Step 3：依赖识别对照（Dependency Identification Comparison）

## 3.1 实验目的

基于 Step 1 获取的 Gradle 实际运行时依赖数据，以及 Step 2 生成的 Dependency-Check NVD 基准扫描报告，对两者进行组件识别结果对照。

本阶段主要验证：

- Dependency-Check 对实际输入 JAR 的识别完整性。
- SHA256 文件哈希的一致性。
- GAV 与 PURL 组件身份的一致性。
- Main Dependencies 与 Related Dependencies 的报告组织方式。
- Central Analyzer 对组件识别证据的补充作用。
- Central Analyzer 异常与正常执行时的 CPE 和 CVE 差异。
- 组件身份识别与漏洞匹配结果之间的关联。

本阶段不重新执行漏洞扫描，不修改 Dependency-Check 源代码，仅基于已有报告进行数据提取、对照和分析。

## 3.2 实验输入

| Input File | Description |
|---|---|
| dependency-files.csv | Gradle 实际运行时依赖基准 |
| direct-dependencies.csv | 直接依赖清单 |
| transitive-dependencies.csv | 传递依赖清单 |
| dependency-check-report.json | 正式 NVD 基准报告 |
| baseline-central-failed/dependency-check-report.json | Central Analyzer 异常扫描报告 |
| scan.log | 正式扫描日志 |

Gradle 基准数据包含以下字段：

| Field | Description |
|---|---|
| FileName | JAR 文件名称 |
| DependencyType | Direct 或 Transitive-only |
| Size | 文件大小 |
| SHA256 | 文件内容哈希 |
| GroupId | Maven Group ID |
| ArtifactId | Maven Artifact ID |
| Version | 实际解析的组件版本 |
| ExpectedPURL | 基于实际 GAV 生成的预期软件包标识 |

Gradle 实际依赖统计：

| Metric | Count |
|---|---:|
| Total Runtime Dependencies | 44 |
| Direct Dependencies | 7 |
| Transitive Dependencies | 37 |
| Unique SHA256 | 44 |
| Unique GAV | 44 |

## 3.3 实验方法

本阶段采用三个层次进行组件识别验证。

### 3.3.1 文件名称对照

提取 Gradle 实际输入文件名称，并与 Dependency-Check JSON 报告中的 Main Dependencies 和 Related Dependencies 进行对照。

验证所有实际输入 JAR 是否出现在扫描报告中。

### 3.3.2 SHA256 对照

在文件名称匹配的基础上，进一步比较实际文件的 SHA256 与扫描报告中的 SHA256。

用于验证扫描报告中的组件记录是否对应相同文件内容。

### 3.3.3 GAV / PURL 对照

使用 Gradle 实际解析的 GroupId、ArtifactId 和 Version 构造预期 PURL。

PURL 格式如下：

```text
pkg:maven/{GroupId}/{ArtifactId}@{Version}
```

将预期 PURL 与 Dependency-Check 报告中的实际 PURL 进行精确对照。

只有文件名称、SHA256 和预期 PURL 同时匹配时，才判定为 Match。

## 3.4 Dependency-Check 报告结构分析

Dependency-Check JSON 报告中的组件记录分为：

- Main Dependencies：主要组件记录。
- Related Dependencies：关联组件记录。

本阶段同时读取以下软件包标识字段：

```text
packages.id
packageIds.id
```

相关组件的身份标识必须从其自身记录中提取，不直接继承所属 Main Dependency 的 PURL。

实际报告结构统计：

| Record Type | Count |
|---|---:|
| Main Dependencies | 30 |
| Related Dependencies | 16 |
| Total Report Records | 46 |
| Unique Report File Names | 46 |

Dependency-Check 的主要组件记录数量并不等于实际输入依赖数量。

因此，仅统计 JSON 报告中的 dependencies 顶层记录，无法完整反映实际输入 JAR 的识别情况。

## 3.5 文件识别完整性验证

| Metric | Actual Result |
|---|---:|
| Input JARs | 44 |
| Report Unique Files | 46 |
| Matched JARs | 44 |
| Missing JARs | 0 |
| Extra Report Files | 2 |
| File Coverage | 100.00% |

文件识别覆盖率计算：

```text
File Coverage = Matched JARs / Input JARs × 100%
              = 44 / 44 × 100%
              = 100.00%
```

全部44个实际输入 JAR 均能够在 Dependency-Check 报告中找到对应记录。

报告中另外存在两个非原始输入文件记录。

额外记录的具体名称、类型及产生机制仍需进一步确认，暂不将其判定为误报或重复记录。

文件识别完整性验收：PASS。

## 3.6 SHA256 文件一致性验证

对每个 Gradle 输入 JAR，检查 Dependency-Check 报告中是否存在具有相同文件名称及 SHA256 的记录。

| Status | Count |
|---|---:|
| Match | 44 |
| Missing | 0 |
| HashUnavailable | 0 |
| HashMismatch | 0 |
| Total | 44 |

SHA256 一致性比例：

```text
44 / 44 × 100% = 100.00%
```

根据后续 PURL 对照结果，全部44个输入组件均满足文件名称和 SHA256 一致的匹配前提。

这说明扫描报告中的对应组件记录与 Gradle 实际收集的输入文件一致。

SHA256 文件一致性验收：PASS。

## 3.7 GAV / PURL 组件身份验证

### 3.7.1 整体匹配结果

| Status | Count |
|---|---:|
| Match | 44 |
| PURLUnavailable | 0 |
| NeedsReview | 0 |
| FileUnmatched | 0 |
| BaselineUnresolved | 0 |
| Total | 44 |

PURL 精确匹配比例：

```text
44 / 44 × 100% = 100.00%
```

全部44个实际输入组件的 PURL 均与 Gradle 基准一致。

### 3.7.2 Main 与 Related 分组结果

| DC Record Type | Status | Count |
|---|---|---:|
| Main | Match | 28 |
| Related | Match | 16 |
| Total | Match | 44 |

实际输入组件分布：

| Record Type | Count | Percentage |
|---|---:|---:|
| Main | 28 | 63.64% |
| Related | 16 | 36.36% |
| Total | 44 | 100.00% |

如果仅解析 Main Dependencies，则会遗漏16个实际输入组件的关联记录。

因此，完整的 Dependency-Check 报告解析逻辑必须同时处理 Main 和 Related Dependencies。

GAV / PURL 组件身份验收：PASS。

需要注意，100%的 PURL 匹配比例仅代表本实验输入组件的软件包身份全部通过对照，并不代表漏洞匹配准确率为100%。

## 3.8 Central Analyzer 异常与正常执行对照

### 3.8.1 实验背景

Step 2 执行过程中，Central Analyzer 曾因 Maven Central Search API 网络响应超时而无法正常完成分析。

异常扫描虽然生成了漏洞报告，但扫描退出码为14。

经过网络排查及重新扫描，Central Analyzer 最终成功完成分析，扫描退出码为0。

在保持目标工程及组件版本不变的情况下，观察到 MySQL Connector 的组件身份和漏洞匹配结果发生明显变化。

本阶段选取以下组件作为重点分析对象：

```text
mysql-connector-java-8.0.8-dmr.jar
```

Gradle 实际组件身份：

| Item | Value |
|---|---|
| GroupId | mysql |
| ArtifactId | mysql-connector-java |
| Version | 8.0.8-dmr |
| DependencyType | Direct |
| ExpectedPURL | pkg:maven/mysql/mysql-connector-java@8.0.8-dmr |

本次对照属于异常扫描与正常扫描之间的观察性实验，不属于严格控制所有变量的 Central Analyzer 启用与禁用实验。

## 3.9 Central Analyzer 对 Evidence 的影响

Dependency-Check 通过不同来源收集组件识别证据，包括：

- File Name Evidence。
- JAR Package Evidence。
- Manifest Evidence。
- Hint Analyzer Evidence。
- Central Evidence。
- POM Evidence。

组件识别证据主要分为 Vendor、Product 和 Version 三类。

### 3.9.1 Evidence 数量对照

| Evidence Type | Failed Scan | Successful Scan | Difference |
|---|---:|---:|---:|
| Vendor Evidence | 11 | 19 | +8 |
| Product Evidence | 14 | 21 | +7 |
| Version Evidence | 2 | 3 | +1 |
| Total | 27 | 43 | +16 |

整体证据数量变化：

```text
Evidence Increase = (43 - 27) / 27 × 100%
                  = 59.26%
```

Central Analyzer 正常运行后，组件识别证据由27条增加至43条。

### 3.9.2 Evidence 来源变化

| Evidence Source | Failed Scan | Successful Scan |
|---|---:|---:|
| Central | 0 | 4 |
| POM | 0 | 13 |
| Other Sources | 27 | 26 |
| Total | 27 | 43 |

正常扫描新增4条 Central Evidence 和13条 POM Evidence，同时原有的一条文件版本证据不再出现。

因此，Evidence 总数净增加16条。

### 3.9.3 Central Evidence 详细分析

| Evidence Type | Source | Name | Value | Confidence |
|---|---|---|---|---|
| Vendor | central | artifactid | mysql-connector-java | HIGHEST |
| Vendor | central | groupid | mysql | HIGHEST |
| Product | central | artifactid | mysql-connector-java | HIGHEST |
| Version | central | version | 8.0.8-dmr | HIGHEST |

Central Analyzer 提供的证据与 Gradle 实际 GAV 一致。

### 3.9.4 POM Evidence 详细分析

正常扫描中新增的 POM 证据包括：

| Name | Value |
|---|---|
| artifactid | mysql-connector-java |
| groupid | mysql |
| name | MySQL Connector/J |
| organization name | Oracle Corporation |
| organization url | http://www.oracle.com |
| url | http://dev.mysql.com/doc/connector-j/en/ |
| version | 8.0.8-dmr |

这些证据补充了组件名称、组织信息、项目地址及实际版本信息。

正常扫描中同时出现 Central 和 POM 元数据，说明成功扫描获得了更完整的组件识别证据。

POM 数据获取的具体内部调用过程尚未通过源代码追踪确认。

### 3.9.5 Version Evidence 对照

异常扫描：

| Source | Name | Value | Confidence |
|---|---|---|---|
| file | version | 8.0.8 | HIGH |
| Manifest | Implementation-Version | 8.0.8-dmr | HIGH |

正常扫描：

| Source | Name | Value | Confidence |
|---|---|---|---|
| central | version | 8.0.8-dmr | HIGHEST |
| Manifest | Implementation-Version | 8.0.8-dmr | HIGH |
| pom | version | 8.0.8-dmr | HIGHEST |

异常扫描中存在8.0.8和8.0.8-dmr两种版本证据。

正常扫描中的版本证据均指向8.0.8-dmr，与 Gradle 实际解析版本一致。

但最终 CPE 仍采用8.0.8作为版本标识。

该现象说明 Maven 软件包版本表示与 CPE 产品版本表示可能存在差异。

## 3.10 Central Analyzer 对 PURL 识别结果的影响

| Item | Failed Scan | Successful Scan |
|---|---|---|
| Expected PURL | pkg:maven/mysql/mysql-connector-java@8.0.8-dmr | Same |
| Reported PURL | Not Reported in packages | pkg:maven/mysql/mysql-connector-java@8.0.8-dmr |
| PURL Confidence | N/A | HIGH |
| Baseline Match | Not Verified | Match |

Central Analyzer 异常扫描中的 packages 字段未输出 PURL。

Central Analyzer 正常扫描后，成功获得与 Gradle 基准一致的软件包标识。

该结果支持 Central Analyzer 正常执行有助于补充 Maven 组件身份信息。

## 3.11 Central Analyzer 对 CPE 识别结果的影响

### 3.11.1 异常扫描 CPE

```text
cpe:2.3:a:oracle:connector\/j:8.0.8:*:*:*:*:*:*:*

cpe:2.3:a:oracle:mysql_connector\/j:8.0.8:*:*:*:*:*:*:*

cpe:2.3:a:oracle:mysql_connectors:8.0.8:*:*:*:*:*:*:*
```

上述三个 CPE 的 Confidence 均为 HIGHEST。

### 3.11.2 正常扫描 CPE

```text
cpe:2.3:a:oracle:mysql_connector\/j:8.0.8:*:*:*:*:*:*:*
```

Confidence：HIGHEST。

### 3.11.3 CPE 差异分析

| Vendor | Product | Version | Failed Scan | Successful Scan | Status |
|---|---|---|---|---|---|
| oracle | connector/j | 8.0.8 | Yes | No | Removed |
| oracle | mysql_connector/j | 8.0.8 | Yes | Yes | Retained |
| oracle | mysql_connectors | 8.0.8 | Yes | No | Removed |

CPE 数量由3个减少至1个，减少比例为66.67%。

正常扫描仅保留 mysql_connector/j 对应的 CPE。

同时需要注意：

- 所有异常扫描 CPE 均具有 HIGHEST 置信度。
- 高置信度不代表对应产品及漏洞适用性已经通过人工验证。
- CPE 候选数量减少与组件识别证据变化同时发生。
- 当前尚未通过源码或逐条匹配记录确认具体 CPE 筛选机制。

## 3.12 Central Analyzer 对 CVE 匹配结果的影响

### 3.12.1 漏洞数量对照

| Metric | Count |
|---|---:|
| Failed Scan CVEs | 19 |
| Successful Scan CVEs | 4 |
| Removed CVEs | 15 |
| Retained CVEs | 4 |
| Added CVEs | 0 |

漏洞记录减少比例：

```text
CVE Reduction = (19 - 4) / 19 × 100%
              = 78.95%
```

### 3.12.2 移除的 CVE

| CVE | Status |
|---|---|
| CVE-2018-3258 | Removed |
| CVE-2019-10219 | Removed |
| CVE-2019-2435 | Removed |
| CVE-2020-1967 | Removed |
| CVE-2021-2471 | Removed |
| CVE-2021-3449 | Removed |
| CVE-2021-3450 | Removed |
| CVE-2021-3711 | Removed |
| CVE-2021-3712 | Removed |
| CVE-2021-44531 | Removed |
| CVE-2021-44532 | Removed |
| CVE-2021-44533 | Removed |
| CVE-2022-21363 | Removed |
| CVE-2022-21824 | Removed |
| CVE-2023-21971 | Removed |

### 3.12.3 保留的 CVE

| CVE | Source | Severity | Status |
|---|---|---|---|
| CVE-2023-22102 | NVD | HIGH | Retained |
| CVE-2019-2692 | NVD | MEDIUM | Retained |
| CVE-2020-2934 | NVD | MEDIUM | Retained |
| CVE-2020-2875 | NVD | MEDIUM | Retained |

正常扫描未出现新增 CVE。

本阶段仅确认15条漏洞记录从目标组件的正常扫描报告中移除。

Removed CVEs 不等同于 False Positives。

具体漏洞是否属于误报、漏报或真实适用漏洞，将在 Step 7 中结合官方漏洞公告进行验证。

## 3.13 Central Analyzer 综合实验结果

| Metric | Failed Scan | Successful Scan | Difference |
|---|---:|---:|---|
| ScanExitCode | 14 | 0 | 恢复正常 |
| Evidence Records | 27 | 43 | +59.26% |
| Central Evidence | 0 | 4 | +4 |
| POM Evidence | 0 | 13 | +13 |
| PURL in packages | Not Reported | Correct Match | 身份信息补充 |
| CPE Count | 3 | 1 | -66.67% |
| CVE Count | 19 | 4 | -78.95% |
| Added CVEs | N/A | 0 | 无新增 |

本次实验观察到以下变化过程：

```text
Central Analyzer 正常执行
          ↓
Central 和 POM 元数据证据增加
          ↓
组件 PURL 与 Gradle 基准一致
          ↓
CPE 候选由3个减少至1个
          ↓
CVE 记录由19条减少至4条
```

上述过程用于展示实验中观察到的关联变化，并不代表已经验证完整的内部因果调用链。

本次实验支持以下判断：

1. 外部组件元数据服务可能影响 Dependency-Check 的组件识别结果。
2. 更完整的组件证据有助于获得准确的软件包身份。
3. 组件身份识别与后续 CPE、CVE 匹配存在关联。
4. 扫描报告成功生成不代表全部分析器正常运行。
5. 分析器异常可能影响漏洞报告的完整性及可靠性。
6. CPE Confidence 不能替代实际漏洞适用性验证。

## 3.14 与 Experiment-03 的实验结果对照

| Metric | Experiment-03 | Experiment-04 |
|---|---:|---:|
| Build Tool | Maven | Gradle |
| Input JARs | 88 | 44 |
| Main Records | 120 | 30 |
| File Name Match | 88 | 44 |
| SHA256 Match | 88 | 44 |
| File Coverage | 100% | 100% |
| Verified PURL Match | 56 | 44 |
| PURLUnavailable | 32 | 0 |
| Verified PURL Match Ratio | 63.64% | 100% |

两个工程均实现100%的文件覆盖及哈希匹配。

但 Experiment-03 和 Experiment-04 使用的 PURL 提取逻辑存在差异。

Experiment-04 对 Related Dependencies 同时检查 packages.id 和 packageIds.id 字段。

Experiment-03 的32个 PURLUnavailable 可能受到之前报告解析方法的影响。

因此，不能直接将两个实验的 PURL 匹配比例差异归因于 Maven、Gradle 或 Dependency-Check 自身的识别能力。

后续应使用统一的 PURL 提取逻辑重新解析 Experiment-03 的 JSON 报告，无需重新扫描。

## 3.15 实验产出

| File | Description | Expected Rows |
|---|---|---:|
| dependency-hash-comparison.csv | 输入文件 SHA256 对照 | 44 |
| dependency-comparison.csv | GAV / PURL 组件身份对照 | 44 |
| dependency-identification-summary.csv | 组件识别综合统计 | 1 |
| central-analyzer-vulnerability-comparison.csv | Central 异常与正常 CVE 差异 | 19 |
| central-analyzer-evidence-comparison.csv | Evidence 数量及来源对照 | 3 |

以上文件为本阶段计划归档的实验产出。

实际文件存在性、CSV 行数及文件完整性需要通过最终验收命令确认。

## 3.16 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| DEP-01 | Gradle Baseline Extraction | 44 JARs | PASS |
| DEP-02 | Main Dependency Extraction | 30 Records | PASS |
| DEP-03 | Related Dependency Extraction | 16 Records | PASS |
| DEP-04 | Input File Coverage | 100% | PASS |
| DEP-05 | Missing File Check | 0 | PASS |
| DEP-06 | SHA256 Consistency | 44/44 | PASS |
| DEP-07 | GAV / PURL Consistency | 44/44 | PASS |
| DEP-08 | Main PURL Match | 28/28 | PASS |
| DEP-09 | Related PURL Match | 16/16 | PASS |
| DEP-10 | MySQL Evidence Comparison | 27 → 43 | PASS |
| DEP-11 | Central Evidence Extraction | 4 Records | PASS |
| DEP-12 | POM Evidence Extraction | 13 Records | PASS |
| DEP-13 | MySQL PURL Comparison | 正常扫描匹配 | PASS |
| DEP-14 | MySQL CPE Comparison | 3 → 1 | PASS |
| DEP-15 | MySQL CVE Comparison | 19 → 4 | PASS |
| DEP-16 | Removed CVE Extraction | 15 CVEs | PASS |
| DEP-17 | Added CVE Extraction | 0 CVEs | PASS |
| DEP-18 | Extra Report File Classification | 2 Records | PENDING |
| DEP-19 | Failed / Successful File Hash Comparison | 待独立确认 | PENDING |
| DEP-20 | CSV Output Acceptance | 待最终检查 | PENDING |
| DEP-21 | Vulnerability Matching Accuracy | Step 7 | NOT VERIFIED |

## 3.17 实验限制

本阶段存在以下实验限制：

1. 额外两个报告文件的具体来源尚未确认。
2. 异常与正常扫描中 MySQL Connector 的 SHA256 一致性仍需独立检查。
3. 两次扫描的网络状态、查询重试及缓存状态未严格控制。
4. Central Analyzer 对 CPE 筛选的具体内部机制尚未进行源码追踪。
5. 异常报告的其他软件包标识字段仍需完整检查。
6. 被移除的15个 CVE 尚未通过官方安全公告验证。
7. Experiment-03 与 Experiment-04 的历史 PURL 提取逻辑尚未统一。
8. 本阶段 CSV 文件的最终完整性验收尚待确认。

以上限制不影响正式 NVD 基准报告中44个输入组件的文件及 PURL 匹配结果，但限制了对 Central Analyzer 与漏洞匹配准确性之间因果关系的进一步判断。

## 3.18 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的依赖识别对照实验。

Gradle 实际输入44个运行时 JAR，Dependency-Check 正式报告生成30个 Main Records 和16个 Related Records。

通过完整解析 Main 和 Related Dependencies，44个实际输入组件全部成功匹配，文件覆盖率达到100%。

全部44个输入组件的 SHA256 和 PURL 均与 Gradle 基准一致，验证了本实验中 Dependency-Check 对实际输入组件的识别完整性及软件包身份一致性。

此外，本阶段针对 MySQL Connector 完成 Central Analyzer 异常与正常扫描对照。

Central Analyzer 正常运行后：

- Evidence 数量由27条增加至43条。
- 新增4条 Central Evidence。
- 新增13条 POM Evidence。
- 获得与 Gradle 基准一致的 PURL。
- CPE 数量由3个减少至1个。
- CVE 数量由19个减少至4个。
- 15个 CVE 从目标组件报告中移除。

上述实验结果表明，外部组件元数据的可用性可能影响组件身份识别及漏洞匹配结果。

该发现为后续漏洞误报验证、外部服务异常处理、网络重试机制及软件封装提供了实验依据。

核心依赖识别功能验收：PASS。

阶段整体状态：PASS WITH PENDING CHECKS。

后续完成额外报告记录分类、文件哈希复核及 CSV 完整性检查后，可以关闭本阶段剩余验收项。

# Step 4：依赖树对照（Dependency Tree Comparison）

## 4.1 实验目的

基于 Gradle runtimeClasspath 依赖树、实际运行时依赖清单及 Dependency-Check 组件识别报告，对工程的依赖关系进行验证。

本阶段主要验证：

- Gradle 依赖树的组件覆盖完整性。
- 直接依赖与传递依赖的分类一致性。
- 请求版本与实际解析版本之间的差异。
- 依赖组件的层级、上游关系及引入路径。
- Gradle 依赖树与 Dependency-Check Main / Related 组件分类之间的关系。
- 依赖树节点与实际组件 GAV、PURL 的一致性。

本阶段不重新执行漏洞扫描，不修改项目源码或 Dependency-Check 源码。

## 4.2 实验输入

| Input File | Description |
|---|---|
| dependency-tree.txt | Gradle runtimeClasspath 原始依赖树 |
| dependency-files.csv | 实际运行时依赖基准 |
| dependency-comparison.csv | Step 3 组件身份对照结果 |
| dependency-check-report.json | Dependency-Check 正式基准报告 |

Gradle 原始依赖树生成状态：

- BUILD SUCCESSFUL
- Configuration：runtimeClasspath
- Execution Duration：51 seconds

## 4.3 实验方法

### 4.3.1 Gradle 依赖树解析

使用 PowerShell 对 Gradle 文本依赖树进行结构化解析。

主要处理以下符号：

| Symbol | Description |
|---|---|
| +--- | 当前层级依赖节点 |
| \--- | 当前层级最后一个依赖节点 |
| 竖线及缩进 | 上游节点及依赖层级 |
| -> | 请求版本与实际解析版本之间的关系 |
| (*) | 已在其他位置展开的重复依赖子树 |
| (c) | Dependency Constraint |
| FAILED | 依赖解析失败 |

通过缩进计算依赖深度，并使用 Stack 维护当前依赖节点的上游关系。

对每个可见依赖节点提取：

- GroupId
- ArtifactId
- RequestedVersion
- ResolvedVersion
- GAV
- Depth
- Parent
- Path
- RepeatedSubtree

### 4.3.2 组件匹配方法

以 Gradle 实际解析的 GAV 作为组件身份匹配基准。

将依赖树解析结果与 dependency-files.csv 进行对照，并结合 Step 3 的 Dependency-Check PURL 匹配结果完成综合验证。

匹配状态定义如下：

| Status | Description |
|---|---|
| Match | 依赖树组件存在、依赖类型一致且组件身份匹配 |
| TreeMissing | 未在依赖树中找到对应 GAV |
| TypeMismatch | 依赖树分类与实际依赖分类不一致 |
| IdentityNeedsReview | Dependency-Check 组件身份需要进一步验证 |

### 4.3.3 依赖路径处理

对于在依赖树中多次出现的组件：

- 保留所有可见依赖路径。
- 提取所有可见上游依赖。
- 选择最短可见路径作为主要展示路径。
- 使用 VisibleOccurrences 记录组件在文本中的出现次数。

由于 Gradle 使用 (*) 省略重复子树，文本中可见的路径不一定覆盖完整依赖图中的全部路径。

## 4.4 直接依赖与传递依赖统计

| Dependency Type | Count | Percentage |
|---|---:|---:|
| Direct | 7 | 15.91% |
| Transitive-only | 37 | 84.09% |
| Total | 44 | 100.00% |

实际依赖树中包含7个直接依赖和37个仅通过其他组件引入的传递依赖。

直接依赖包括：

| GroupId | ArtifactId | Resolved Version |
|---|---|---|
| org.springframework.boot | spring-boot-starter-groovy-templates | 1.5.13.RELEASE |
| org.springframework.boot | spring-boot-starter-jdbc | 1.5.13.RELEASE |
| org.springframework.boot | spring-boot-starter-web | 1.5.13.RELEASE |
| org.codehaus.groovy | groovy-all | 2.4.12 |
| commons-collections | commons-collections | 3.2 |
| com.h2database | h2 | 1.4.197 |
| mysql | mysql-connector-java | 8.0.8-dmr |

依赖树分类与 Gradle 实际运行时依赖基准完全一致。

## 4.5 Gradle 版本解析分析

在 Gradle 依赖树中共观察到8处版本解析箭头。

其中4处属于未显式指定版本的依赖获得实际解析版本，另外4处属于请求版本与实际解析版本不同。

### 4.5.1 请求版本与实际版本差异

| ArtifactId | Requested Version | Resolved Version |
|---|---|---|
| slf4j-api | 1.7.22 | 1.7.25 |
| jboss-logging | 3.3.0.Final | 3.3.2.Final |
| classmate | 1.3.1 | 1.3.4 |
| jackson-core | 2.8.10 | 2.8.11 |

### 4.5.2 未显式指定版本的依赖

| ArtifactId | Resolved Version |
|---|---|
| spring-boot-starter-groovy-templates | 1.5.13.RELEASE |
| spring-boot-starter-jdbc | 1.5.13.RELEASE |
| spring-boot-starter-web | 1.5.13.RELEASE |
| h2 | 1.4.197 |

实际漏洞扫描应以构建工具最终解析并收集的组件版本为准，而不是仅依据项目配置中声明的请求版本。

例如 jackson-core 的请求版本为2.8.10，但实际扫描文件为 jackson-core-2.8.11.jar。

本实验使用实际解析版本进行 GAV 和 PURL 匹配。

## 4.6 依赖树完整性验证

| Metric | Actual Result |
|---|---:|
| Expected Input Components | 44 |
| Unique Tree GAVs | 44 |
| Matched Components | 44 |
| TreeMissing | 0 |
| TypeMismatch | 0 |
| IdentityNeedsReview | 0 |

依赖树组件匹配比例：

```text
Tree Match Ratio = 44 / 44 × 100%
                 = 100.00%
```

全部44个实际运行时组件均能够在 Gradle 文本依赖树中找到对应的 GAV。

同时，全部组件的依赖分类及 Step 3 组件身份匹配结果均满足验证条件。

依赖树组件完整性验收：PASS。

## 4.7 依赖深度分析

按照每个实际组件在文本依赖树中的最短可见路径进行统计。

| Depth | Component Count | Percentage |
|---|---:|---:|
| 1 | 7 | 15.91% |
| 2 | 4 | 9.09% |
| 3 | 15 | 34.09% |
| 4 | 15 | 34.09% |
| 5 | 3 | 6.82% |
| Total | 44 | 100.00% |

其中30个组件的最短可见路径深度为3或4，占全部实际依赖的68.18%。

最大深度统计：

| Metric | Depth |
|---|---:|
| MaximumVisibleDepth | 7 |
| Maximum Selected Visible Depth | 5 |

原始依赖树中存在同一组件通过不同路径被引入的情况。

MaximumVisibleDepth 表示全部可见节点中的最大深度，而组件深度分布采用每个组件的最短可见路径进行统计。

因此，两项指标之间存在差异。

由于 Gradle 省略了部分重复子树，最短可见路径不一定是完整依赖图中的实际最短路径。

## 4.8 Gradle 与 Dependency-Check 分类对照

Gradle 使用 Direct 和 Transitive-only 表示组件的实际依赖关系。

Dependency-Check 使用 Main 和 Related 表示扫描报告中的组件组织及归并关系。

实际对照结果：

| Gradle Dependency Type | DC Main | DC Related | Total |
|---|---:|---:|---:|
| Direct | 4 | 3 | 7 |
| Transitive-only | 24 | 13 | 37 |
| Total | 28 | 16 | 44 |

本表仅统计44个实际输入 JAR，不包含 Dependency-Check 额外生成的两个报告文件记录。

### 4.8.1 Direct Dependency 分析

7个直接依赖中：

- 4个被记录为 Main Dependency。
- 3个被记录为 Related Dependency。

### 4.8.2 Transitive Dependency 分析

37个传递依赖中：

- 24个被记录为 Main Dependency。
- 13个被记录为 Related Dependency。

### 4.8.3 分类差异结论

实验结果表明：

- Main Dependency 不等同于 Direct Dependency。
- Related Dependency 不等同于 Transitive Dependency。
- Dependency-Check 的组件归并关系不能直接替代原始工程依赖树。
- 完整的依赖路径需要结合 Maven 或 Gradle 构建工具提供的数据进行分析。

因此，在后续软件封装或 Web 端展示中，应分别保存实际依赖关系和扫描报告组件归并关系。

## 4.9 代表性依赖路径

以下路径根据原始 Gradle 文本依赖树提取。

### 4.9.1 Commons Collections

```text
ROOT
└── commons-collections:commons-collections:3.2
```

Dependency Type：Direct。

### 4.9.2 MySQL Connector

```text
ROOT
└── mysql:mysql-connector-java:8.0.8-dmr
```

Dependency Type：Direct。

### 4.9.3 Jackson Databind

```text
ROOT
└── spring-boot-starter-groovy-templates:1.5.13.RELEASE
    └── spring-boot-starter-web:1.5.13.RELEASE
        └── jackson-databind:2.8.11.1
```

Dependency Type：Transitive-only。

由于 spring-boot-starter-web 同时也是直接依赖，Jackson Databind 还可以通过该直接依赖引入。

但对应子树在原始文本中被 (*) 省略。

### 4.9.4 Tomcat Embed Core

```text
ROOT
└── spring-boot-starter-groovy-templates:1.5.13.RELEASE
    └── spring-boot-starter-web:1.5.13.RELEASE
        └── spring-boot-starter-tomcat:1.5.13.RELEASE
            └── tomcat-embed-core:8.5.31
```

Dependency Type：Transitive-only。

以上路径用于说明实际组件如何通过上游依赖引入工程，不代表已经枚举全部可能的依赖路径。

## 4.10 实验产出

本阶段生成统一的依赖树对照报告：

```text
reports/dependency-tree-comparison.csv
```

CSV 主要字段包括：

| Field | Description |
|---|---|
| FileName | 实际 JAR 文件名称 |
| GroupId | 组件组织名称 |
| ArtifactId | 组件名称 |
| Version | 实际解析版本 |
| Scope | runtimeClasspath |
| Depth | 最短可见路径深度 |
| DependencyType | Gradle 基准依赖类型 |
| TreeDependencyType | 依赖树解析类型 |
| GradleParent | 可见上游依赖 |
| GradlePath | 最短可见依赖路径 |
| AllVisiblePaths | 全部已提取的可见路径 |
| VisibleOccurrences | 可见节点出现次数 |
| DCRecordType | Main / Related |
| DCMainComponent | 所属主要组件 |
| ExpectedPURL | 预期 PURL |
| ReportedPURL | 实际报告 PURL |
| Status | 综合匹配状态 |

文件验收结果：

| Metric | Result |
|---|---|
| FileName | dependency-tree-comparison.csv |
| File Size | 42,614 Bytes |
| Expected Rows | 44 |
| Actual Rows | 44 |
| Matched Rows | 44 |
| LastWriteTime | 2026-12-10 16:15:49 |
| Status | PASS |

## 4.11 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| TREE-01 | Gradle Dependency Tree Parsing | 成功 | PASS |
| TREE-02 | Unique Tree GAV Extraction | 44 | PASS |
| TREE-03 | Direct Dependency Validation | 7 | PASS |
| TREE-04 | Transitive Dependency Validation | 37 | PASS |
| TREE-05 | Missing Tree Components | 0 | PASS |
| TREE-06 | Dependency Type Consistency | 0 Mismatch | PASS |
| TREE-07 | Component Identity Consistency | 0 NeedsReview | PASS |
| TREE-08 | Version Resolution Handling | 8条解析记录 | PASS |
| TREE-09 | Dependency Depth Extraction | 已统计 | PASS |
| TREE-10 | Visible Parent and Path Extraction | 已生成 | PASS |
| TREE-11 | Main / Related Classification | 28 / 16 | PASS |
| TREE-12 | CSV Generation | 成功 | PASS |
| TREE-13 | CSV Row Validation | 44/44 | PASS |
| TREE-14 | Comprehensive Component Match | 100% | PASS |
| TREE-15 | Complete Dependency Graph Reconstruction | 未执行 | NOT VERIFIED |

## 4.12 实验限制

1. Gradle 使用 (*) 省略重复依赖子树，因此文本依赖树不包含全部完整路径。
2. 本阶段 Depth 表示最短可见路径深度，不保证等于完整依赖图中的最短深度。
3. GradleParent 和 AllVisiblePaths 仅表示原始文本中能够提取的关系。
4. Dependency-Check 的 Main / Related 分类不能直接表示实际父子依赖关系。
5. 本阶段验证的是组件覆盖、依赖分类及可见路径一致性，未验证 Dependency-Check 独立重建完整依赖图的能力。
6. 漏洞匹配准确性将在 Step 7 进一步验证。

## 4.13 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的 Gradle 依赖树对照实验。

Gradle 实际运行时依赖共44个组件，其中7个为直接依赖，37个为传递依赖。

通过解析 Gradle 文本依赖树并结合 Step 3 的组件身份识别结果，全部44个组件通过 GAV、依赖类型及 PURL 综合对照，匹配比例为100%。

实验中未发现依赖树组件缺失、依赖类型不一致或组件

# Step 5：直接依赖与完整依赖扫描对照（Direct vs Full Dependency Scan Comparison）

## 5.1 实验目的

通过比较直接依赖扫描与完整运行时依赖扫描的漏洞检测结果，验证扫描范围对漏洞报告完整性的影响。

本阶段主要验证：

- Dependency-Check 对指定依赖范围的扫描能力。
- 直接依赖与完整依赖扫描的漏洞数量差异。
- 两组扫描的 CVE 交集与差集。
- 完整扫描独有漏洞的组件归属。
- 传递依赖对漏洞检测结果的影响。
- 不同扫描范围下的漏洞严重程度分布。

## 5.2 实验设计

本阶段设置两个实验组。

| Item | Group A | Group B |
|---|---|---|
| ScanType | Direct Only | Full Runtime |
| Input JARs | 7 | 44 |
| Direct Dependencies | 7 | 7 |
| Transitive-only Dependencies | 0 | 37 |
| Scan Directory | build/direct-dependencies | build/all-dependencies |
| Central Analyzer | Enabled | Enabled |
| OSS Index | Disabled | Disabled |
| Database Update | Disabled | Disabled |
| CLI Version | 13.0.1-SNAPSHOT | 13.0.1-SNAPSHOT |

Group B 直接复用 Step 2 的正式 NVD 基准扫描结果。

本阶段仅额外执行 Group A 扫描。

两组实验使用相同的扫描工具、主要分析器配置及本地漏洞数据库路径，主要实验变量为扫描范围。

数据库实际时间戳一致性仍需补充确认。

## 5.3 Direct Only 扫描命令

```powershell
.\cli\target\release\bin\dependency-check.bat `
--project "$projectName Direct Dependencies" `
--scan "$project\build\direct-dependencies" `
--data "$data" `
--noupdate `
--disableOssIndex `
--proxyserver 127.0.0.1 `
--proxyport 7897 `
--format HTML `
--format JSON `
--prettyPrint `
--out "$directOut" `
--log "$directOut\scan.log"
```

## 5.4 扫描运行验收

| Metric | Actual Result |
|---|---:|
| ScanExitCode | 0 |
| ErrorCount | 0 |
| WarningCount | 0 |

直接依赖扫描正常完成，成功获得可用于后续分析的 JSON 报告。

## 5.5 整体扫描结果对照

| Metric | Direct Only | Full Runtime |
|---|---:|---:|
| InputJars | 7 | 44 |
| MainDependencyRecords | 7 | 30 |
| VulnerableMainRecords | 5 | 17 |
| VulnerabilityRecords | 20 | 271 |
| UniqueCVEs | 20 | 181 |
| CRITICAL | 4 | 59 |
| HIGH | 9 | 109 |
| MEDIUM | 7 | 93 |
| LOW | 0 | 10 |

完整运行时依赖扫描报告包含181个唯一 CVE，而直接依赖扫描仅包含20个。

完整扫描的唯一 CVE 数量为直接依赖扫描的9.05倍。

## 5.6 CVE 集合对照

分别提取两个扫描报告中的唯一 CVE 集合。

定义：

- A：Direct Only CVE Set。
- B：Full Runtime CVE Set。
- CommonCVEs：A与B的交集。
- FullOnlyCVEs：存在于B但不存在于A的CVE。
- DirectOnlyCVEs：存在于A但不存在于B的CVE。

实际结果：

| Metric | Count |
|---|---:|
| DirectUniqueCVEs | 20 |
| FullUniqueCVEs | 181 |
| CommonCVEs | 20 |
| FullOnlyCVEs | 161 |
| DirectOnlyCVEs | 0 |

直接依赖扫描报告中的全部20个唯一 CVE 均存在于完整扫描报告中。

直接扫描 CVE 集合为完整扫描 CVE 集合的真子集。

## 5.7 相对漏洞覆盖率

```text
Relative Coverage = CommonCVEs / FullUniqueCVEs × 100%
                  = 20 / 181 × 100%
                  = 11.05%
```

完整扫描独有 CVE 占比：

```text
Full Only Ratio = FullOnlyCVEs / FullUniqueCVEs × 100%
                = 161 / 181 × 100%
                = 88.95%
```

仅扫描直接依赖时，只能覆盖完整扫描报告中11.05%的唯一 CVE。

完整扫描报告中的另外161个 CVE 未出现在直接扫描报告中。

上述指标为相对于完整扫描报告的覆盖率，不代表经过人工标注验证的漏洞检测召回率。

## 5.8 完整扫描独有漏洞分析

### 5.8.1 依赖类型分布

结合 Step 4 生成的 dependency-tree-comparison.csv，对完整扫描独有 CVE 所关联的主要报告组件进行依赖类型匹配。

| DependencyType | VulnerabilityRecords |
|---|---:|
| Direct | 0 |
| Transitive-only | 249 |
| Unresolved | 0 |
| Total | 249 |

249条完整扫描独有漏洞记录所属的主要报告组件全部为传递依赖。

161个完整扫描独有的唯一 CVE 对应249条漏洞记录。

该差异由同一个 CVE 在不同组件记录中重复出现产生。

### 5.8.2 组件分布

| FileName | VulnerabilityRecords |
|---|---:|
| tomcat-embed-websocket-8.5.31.jar | 61 |
| tomcat-embed-core-8.5.31.jar | 60 |
| jackson-databind-2.8.11.1.jar | 59 |
| spring-web-4.3.17.RELEASE.jar | 27 |
| spring-core-4.3.17.RELEASE.jar | 26 |
| snakeyaml-1.17.jar | 8 |
| hibernate-validator-5.3.6.Final.jar | 4 |
| logback-core-1.1.11.jar | 2 |
| jackson-core-2.8.11.jar | 1 |
| jackson-annotations-2.8.0.jar | 1 |
| Total | 249 |

完整扫描独有漏洞记录分布于10个传递依赖主记录。

其中前五个组件共关联233条漏洞记录，占完整扫描独有漏洞记录的93.57%。

需要注意，本阶段组件归属以 Dependency-Check 的主要报告记录为依据，不将主记录中的漏洞自动归属至所有 Related Dependencies。

### 5.8.3 漏洞严重程度分布

| Severity | Records | Percentage |
|---|---:|---:|
| CRITICAL | 55 | 22.09% |
| HIGH | 100 | 40.16% |
| MEDIUM | 84 | 33.73% |
| LOW | 10 | 4.02% |
| Total | 249 | 100.00% |

CRITICAL 与 HIGH 级别记录合计155条，占62.25%。

实验观察到，扫描范围缩小不仅影响漏洞报告数量，也可能导致高严重程度漏洞记录未被报告。

## 5.9 漏洞统计口径分析

本阶段存在三种不同的漏洞差异统计方式。

| Metric | Result |
|---|---:|
| Vulnerability Record Count Difference | 251 |
| Unique CVE Difference | 161 |
| Full Only CVE-associated Records | 249 |

完整扫描报告共有271条漏洞记录。

其中249条记录关联完整扫描独有的 CVE，剩余22条记录关联两组共有的 CVE。

直接依赖扫描报告中，两组共有的 CVE 对应20条漏洞记录。

因此，完整扫描相比直接扫描还多出2条与共有 CVE 相关的报告记录。

上述结果说明，项目级唯一 CVE 数量与组件级漏洞记录数量属于不同统计维度。

在后续漏洞去重处理中，应分别保留：

- Project-level CVE。
- Component-level Vulnerability。
- Source-level Vulnerability。

具体组件级唯一性将在 Step 8 中验证。

## 5.10 与 Experiment-03 的横向对照

| Metric | Experiment-03 | Experiment-04 |
|---|---:|---:|
| Build Tool | Maven | Gradle |
| Input JARs | 88 | 44 |
| Direct Dependencies | 14 | 7 |
| Transitive Dependencies | 74 | 37 |
| Direct Unique CVEs | 9 | 20 |
| Full Unique CVEs | 109 | 181 |
| Common CVEs | 9 | 20 |
| Full Only CVEs | 100 | 161 |
| Direct Only CVEs | 0 | 0 |
| Relative Coverage | 8.26% | 11.05% |
| Full Only Ratio | 91.74% | 88.95% |

两个实验均观察到，仅扫描直接依赖会遗漏完整运行时扫描报告中绝大部分唯一 CVE。

Experiment-03 与 Experiment-04 分别采用 Maven 和 Gradle 构建工具。

两组结果支持在 SCA 扫描中纳入实际解析的传递依赖，但由于工程规模、版本及组件组成不同，不能直接进行漏洞检测准确率的横向比较。

## 5.11 实验产出

| File | Description | Actual Rows |
|---|---|---:|
| scan-scope-comparison.csv | Direct与Full整体统计对照 | 2 |
| full-only-vulnerabilities.csv | 完整扫描独有CVE关联记录 | 249 |

CSV 验收结果：

| File | Exists | Rows | Status |
|---|---|---:|---|
| scan-scope-comparison.csv | True | 2 | PASS |
| full-only-vulnerabilities.csv | True | 249 | PASS |

两个 CSV 文件均已成功生成，行数符合实际实验统计结果。

## 5.12 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| SCOPE-01 | Direct Only Scan | ExitCode=0 | PASS |
| SCOPE-02 | Error Check | 0 | PASS |
| SCOPE-03 | Warning Check | 0 | PASS |
| SCOPE-04 | Direct Dependency Input | 7 JARs | PASS |
| SCOPE-05 | Full Dependency Input | 44 JARs | PASS |
| SCOPE-06 | Direct Unique CVE Extraction | 20 | PASS |
| SCOPE-07 | Full Unique CVE Extraction | 181 | PASS |
| SCOPE-08 | Common CVE Extraction | 20 | PASS |
| SCOPE-09 | Full Only CVE Extraction | 161 | PASS |
| SCOPE-10 | Direct Only CVE Extraction | 0 | PASS |
| SCOPE-11 | Relative Coverage Calculation | 11.05% | PASS |
| SCOPE-12 | Full Only Record Extraction | 249 | PASS |
| SCOPE-13 | Dependency Type Classification | 249 Transitive-only | PASS |
| SCOPE-14 | Severity Classification | 249 Records | PASS |
| SCOPE-15 | Scope Comparison CSV | 2 Rows | PASS |
| SCOPE-16 | Full Only CSV | 249 Rows | PASS |
| SCOPE-17 | Data Source and Timestamp Consistency | 待补充检查 | PENDING |
| SCOPE-18 | Analyzer Duration | 待补充统计 | PENDING |
| SCOPE-19 | Vulnerability Matching Accuracy | Step 7验证 | NOT VERIFIED |

## 5.13 实验限制

1. 完整扫描报告并不是经过人工验证的真实漏洞全集。
2. RelativeCoverage 不等于实际漏洞检测召回率。
3. 漏洞记录数量不等于唯一 CVE 数量。
4. Main / Related 归并差异可能影响组件级漏洞记录分布。
5. 本阶段仅验证扫描范围对报告结果的影响，不直接验证每个 CVE 的实际适用性。
6. 两次扫描的网络及缓存状态未经严格控制。
7. Direct Only 报告的漏洞来源及数据库时间戳仍需补充确认。
8. Direct Only 扫描的具体分析器耗时尚未提供。

## 5.14 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的直接依赖与完整运行时依赖扫描对照。

直接依赖扫描输入7个JAR，获得20条漏洞记录及20个唯一CVE。

完整运行时依赖扫描输入44个JAR，获得271条漏洞记录及181个唯一CVE。

两个扫描报告共有20个唯一CVE，完整扫描额外报告161个唯一CVE，直接扫描不存在独有CVE。

直接依赖扫描相对覆盖率为11.05%。

完整扫描独有CVE对应249条漏洞记录，其主要报告组件全部属于传递依赖，其中155条为CRITICAL或HIGH级别记录。

结合 Experiment-03 的实验结果，可以观察到传递依赖对软件成分分析报告的完整性具有重要影响。

在后续 Dependency-Check 软件封装中，应优先支持完整运行时依赖收集与扫描，并区分直接依赖扫描和完整依赖扫描模式。

核心扫描范围对照功能验收：PASS。

阶段整体状态：PASS WITH PENDING CHECKS。

## 5.15 数据源一致性补充验证

| Metric | Direct Only | Full Runtime | Status |
|---|---|---|---|
| EngineVersion | 13.0.1-SNAPSHOT | 13.0.1-SNAPSHOT | PASS |
| Vulnerability Source | NVD | NVD | PASS |
| NVD API Last Checked | 2026-12-08T10:16:35+08 | 2026-12-08T10:16:35+08 | PASS |
| NVD API Last Modified | 2026-12-08T02:06:56Z | 2026-12-08T02:06:56Z | PASS |

两组扫描的引擎版本、漏洞来源及 NVD 数据库时间戳完全一致，满足本阶段数据源一致性验收要求。

## 5.16 扫描耗时补充分析

| Analyzer | Direct Only | Full Runtime |
|---|---:|---:|
| Input JARs | 7 | 44 |
| Central Analyzer | 0s | 345s |
| Analysis Complete | 3s | 348s |

Direct Only 扫描的 Central Analyzer 耗时显著低于 Full Runtime 扫描。

该现象可能与扫描范围缩小及之前完整扫描建立的查询缓存有关。

由于未控制网络及缓存状态，且未独立验证缓存命中情况，本次耗时结果仅作为观察性性能数据，不作为严格性能基准。

## 5.17 最终验收更新

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| SCOPE-17 | Data Source and Timestamp Consistency | 完全一致 | PASS |
| SCOPE-18 | Analyzer Duration | Central 0s / Total 3s | PASS |

本阶段原有待确认事项均已完成。

Final Status: PASS.

# Step 6：OSS Index 验证（OSS Index Verification）

## 6.1 实验目的

在 NVD 基准扫描基础上引入 OSS Index 漏洞数据源，验证 Dependency-Check 的多数据源漏洞检测能力。

本阶段主要验证：

- Sonatype Guide PAT 认证及 OSS Index 分析器运行。
- NVD 与 OSS Index 联合漏洞检测能力。
- 两种数据源的漏洞记录数量及唯一 CVE 集合。
- OSS Index 相对于 NVD 的漏洞信息补充能力。
- 联合扫描前后的 NVD 数据一致性。
- 多数据源扫描对组件报告组织方式的潜在影响。

## 6.2 实验配置

| Item | Group B | Group C |
|---|---|---|
| Scan Type | NVD Only | NVD + OSS Index |
| Input JARs | 44 | 44 |
| Scan Directory | build/all-dependencies | build/all-dependencies |
| Engine Version | 13.0.1-SNAPSHOT | 13.0.1-SNAPSHOT |
| Central Analyzer | Enabled | Enabled |
| NVD | Enabled | Enabled |
| OSS Index | Disabled | Enabled |
| Database Update | Disabled | Disabled |
| Report Format | HTML、JSON | HTML、JSON |

Group B 复用 Step 2 正式 NVD 基准扫描报告。

Group C 使用相同输入组件，额外启用 OSS Index。

## 6.3 联合扫描命令

```powershell
.\cli\target\release\bin\dependency-check.bat `
--project "$projectName NVD and OSS Index" `
--scan "$project\build\all-dependencies" `
--data "$data" `
--noupdate `
--ossIndexPassword "$ossToken" `
--ossIndexUrl "https://api.guide.sonatype.com" `
--ossIndexRemoteErrorWarnOnly false `
--proxyserver 127.0.0.1 `
--proxyport 7897 `
--format HTML `
--format JSON `
--prettyPrint `
--out "$ossOut" `
--log "$ossOut\scan.log"
```

认证凭据通过 PowerShell 变量传递，不在实验文档或版本控制仓库中保存实际 Token。

## 6.4 扫描运行结果

| Metric | Actual Result |
|---|---:|
| ScanExitCode | 0 |
| ErrorCount | 0 |
| WarningCount | 1 |

联合扫描成功完成，并获得 OSSINDEX 来源的漏洞记录。

当前存在一条 WARN 日志，其具体内容仍需确认。

## 6.5 多数据源扫描整体结果

| Metric | NVD Only | Combined Scan |
|---|---:|---:|
| InputJars | 44 | 44 |
| MainRecords | 30 | 37 |
| VulnerableMainRecords | 17 | 25 |
| NVDRecords | 271 | 412 |
| OSSIndexRecords | 0 | 56 |
| TotalVulnerabilityRecords | 271 | 468 |
| UniqueNVDCVEs | 181 | 181 |
| TotalUniqueCVEs | 181 | 237 |

联合扫描共获得468条漏洞记录，其中412条来源于NVD，56条来源于OSSINDEX。

## 6.6 CVE 集合对照

| Metric | Count |
|---|---:|
| BaselineNVDUniqueCVEs | 181 |
| CombinedNVDUniqueCVEs | 181 |
| OSSIndexUniqueCVEs | 56 |
| CommonSourceCVEs | 0 |
| NVDOnlyCVEs | 181 |
| OSSIndexOnlyCVEs | 56 |
| CombinedUniqueCVEs | 237 |
| NewCombinedCVEs | 56 |
| LostBaselineCVEs | 0 |

联合扫描报告完整保留 NVD 基准报告中的181个唯一CVE，并新增56个唯一CVE。

新增CVE比例：

AdditionalCoverageRatio = 56 / 181 × 100% = 30.94%

OSS Index 在本次联合扫描中提供了 NVD 基准报告未包含的漏洞信息。

该比例表示相对于基准报告的新增CVE比例，不代表经过人工标注验证的真实漏洞召回率增幅。

## 6.7 OSS Index 漏洞组件分布

| FileName | OSSIndexRecords | NVDRecords |
|---|---:|---:|
| jackson-databind-2.8.11.1.jar | 10 | 59 |
| spring-web-4.3.17.RELEASE.jar | 7 | 27 |
| logback-core-1.1.11.jar | 7 | 2 |
| spring-expression-4.3.17.RELEASE.jar | 7 | 26 |
| spring-webmvc-4.3.17.RELEASE.jar | 6 | 26 |
| mysql-connector-java-8.0.8-dmr.jar | 3 | 4 |
| logback-classic-1.1.11.jar | 3 | 2 |
| spring-core-4.3.17.RELEASE.jar | 3 | 26 |
| tomcat-embed-core-8.5.31.jar | 2 | 60 |
| jackson-core-2.8.11.jar | 2 | 1 |
| tomcat-juli-8.5.31.jar | 1 | 0 |
| hibernate-validator-5.3.6.Final.jar | 1 | 4 |
| commons-collections-3.2.jar | 1 | 1 |
| spring-beans-4.3.17.RELEASE.jar | 1 | 26 |
| spring-context-4.3.17.RELEASE.jar | 1 | 26 |
| spring-boot-1.5.13.RELEASE.jar | 1 | 9 |

OSS Index 漏洞记录共分布于16个主要报告组件。

其中 jackson-databind 获得10条OSSINDEX漏洞记录，为本次报告中OSSINDEX漏洞记录最多的组件。

tomcat-juli 的联合扫描主记录没有NVD漏洞记录，但存在1条OSSINDEX漏洞记录，体现出多数据源报告结果之间的差异。

上述漏洞是否正确匹配实际组件及版本，将在 Step 7 验证。

## 6.8 OSS Index 漏洞严重程度

| Severity | Records | Percentage |
|---|---:|---:|
| CRITICAL | 2 | 3.57% |
| HIGH | 23 | 41.07% |
| MEDIUM | 26 | 46.43% |
| LOW | 5 | 8.93% |
| Total | 56 | 100.00% |

CRITICAL与HIGH级别记录共25条，占44.64%。

## 6.9 NVD 基准一致性验证

| Metric | Actual Result |
|---|---:|
| BaselineNVDRecords | 271 |
| CombinedNVDRecords | 412 |
| NVDRecordDifference | 141 |
| BaselineNVDUniqueCVEs | 181 |
| CombinedNVDUniqueCVEs | 181 |
| NewNvdCVEs | 0 |
| RemovedNvdCVEs | 0 |

联合扫描与基准扫描的唯一NVD CVE集合完全一致。

但NVD漏洞记录数量由271条增加至412条，增加141条。

NVD记录增长比例为52.03%。

该现象说明项目级唯一CVE数量与组件级漏洞记录数量属于不同统计维度。

同时，联合扫描的主要组件记录数量由30个增加至37个。

结合 Experiment-03 的观察结果，推测多数据源扫描可能影响部分组件的报告归并关系。

该假设尚未通过组件级漏洞记录差集分析验证。

具体记录差异及漏洞去重将在 Step 8 进一步研究。

## 6.10 多数据源 CVE 重叠分析

本次联合报告中：

- NVD唯一CVE：181。
- OSSINDEX唯一CVE：56。
- 两个来源的CVE交集：0。

该结果仅说明最终联合扫描报告中，按source字段分类的CVE集合没有重叠。

不能直接证明NVD与OSS Index原始漏洞数据库不存在相同漏洞。

Dependency-Check内部漏洞匹配、来源选择及去重机制可能影响最终报告结果。

本阶段未独立获取两个数据源的原始查询结果，因此不对其内部去重机制进行确定性判断。

## 6.11 与 Experiment-03 横向对照

| Metric | Experiment-03 | Experiment-04 |
|---|---:|---:|
| Build Tool | Maven | Gradle |
| Input JARs | 88 | 44 |
| BaselineNVDRecords | 124 | 271 |
| CombinedNVDRecords | 418 | 412 |
| NVDRecordDifference | 294 | 141 |
| BaselineNVDUniqueCVEs | 109 | 181 |
| CombinedNVDUniqueCVEs | 109 | 181 |
| OSSIndexRecords | 67 | 56 |
| OSSIndexUniqueCVEs | 66 | 56 |
| TotalVulnerabilityRecords | 485 | 468 |
| CombinedUniqueCVEs | 175 | 237 |
| NewCombinedCVEs | 66 | 56 |
| LostBaselineCVEs | 0 | 0 |
| AdditionalCoverageRatio | 60.55% | 30.94% |

两个不同构建工具的测试工程均观察到：

1. OSS Index为NVD基准扫描提供额外CVE信息。
2. 联合扫描保留原有NVD CVE集合。
3. 联合扫描中的NVD漏洞记录数量增加。
4. 唯一NVD CVE数量保持不变。

以上现象为后续多数据源检测及组件级漏洞去重研究提供实验依据。

## 6.12 实验产出

| File | Description | Actual Rows |
|---|---|---:|
| multi-source-scan-comparison.csv | 多数据源漏洞统计 | 3 |
| vulnerability-source-comparison.csv | CVE来源及集合对照 | 237 |

文件验收结果：

| File | Exists | Rows | Status |
|---|---|---:|---|
| multi-source-scan-comparison.csv | True | 3 | PASS |
| vulnerability-source-comparison.csv | True | 237 | PASS |

联合扫描原始报告存放于 reports/oss-index/ 目录。

## 6.13 功能验收

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| OSS-01 | Combined CLI Execution | ExitCode=0 | PASS |
| OSS-02 | Error Check | 0 | PASS |
| OSS-03 | Warning Check | 1，内容待确认 | PENDING |
| OSS-04 | OSS Index Result Extraction | 56 Records | PASS |
| OSS-05 | NVD Result Extraction | 412 Records | PASS |
| OSS-06 | Combined Report Statistics | 468 Records | PASS |
| OSS-07 | Unique CVE Extraction | 237 CVEs | PASS |
| OSS-08 | Additional CVE Detection | 56 CVEs | PASS |
| OSS-09 | NVD CVE Set Consistency | 完全一致 | PASS |
| OSS-10 | Lost Baseline CVEs | 0 | PASS |
| OSS-11 | Additional Coverage Ratio | 30.94% | PASS |
| OSS-12 | OSS Index Severity Classification | 56 Records | PASS |
| OSS-13 | Component Distribution | 16 Main Records | PASS |
| OSS-14 | Multi-source CSV Validation | 3 Rows | PASS |
| OSS-15 | CVE Source CSV Validation | 237 Rows | PASS |
| OSS-16 | Database Timestamp Validation | 待确认 | PENDING |
| OSS-17 | Analyzer Duration | 待确认 | PENDING |
| OSS-18 | Vulnerability Matching Accuracy | Step 7 | NOT VERIFIED |
| OSS-19 | Component-level Record Difference | Step 8 | NOT VERIFIED |

## 6.14 实验限制

1. OSS Index新增CVE不代表全部已经验证为真实适用漏洞。
2. 新增CVE比例不等于实际漏洞检测召回率增幅。
3. 联合报告中的数据源CVE交集为0，不代表原始漏洞数据库不存在重叠。
4. 新增141条NVD记录的具体组件归属变化尚未完成验证。
5. Main与Related组件归并变化的具体内部机制尚未进行源码追踪。
6. 联合扫描警告内容、数据库时间戳及分析器耗时仍需补充确认。
7. 未严格控制OSS Index及Central Analyzer的缓存状态，不能据此确认每条记录均来自实时远程请求。

## 6.15 实验结论

本阶段成功完成 Damn Vulnerable Spring Boot App 的NVD与OSS Index联合漏洞扫描。

联合扫描输入44个JAR，获得37个主要组件记录，其中25个主要记录关联漏洞。

共获得468条漏洞记录及237个唯一CVE。

OSS Index贡献56条漏洞记录及56个唯一CVE，相比NVD基准报告新增30.94%的唯一CVE。

联合扫描完整保留原有181个NVD CVE，未发现基准CVE丢失。

此外，联合扫描NVD漏洞记录由271条增加至412条，但唯一NVD CVE集合保持不变。

该现象与Experiment-03的观察结果一致，值得在后续组件级漏洞去重实验中进一步研究。

核心OSS Index联合检测功能验收：PASS。

阶段整体状态：PASS WITH PENDING CHECKS。

## 6.16 Warning 补充验证

联合扫描共出现一条 WARN 日志。

警告内容为命令行传递 OSS Index 认证密码可能存在安全风险，建议使用 properties 文件及 analyzer.ossindex.password 配置项。

该警告属于凭据安全配置建议，不属于分析器功能执行异常。

| Metric | Result |
|---|---|
| ScanExitCode | 0 |
| ErrorCount | 0 |
| WarningCount | 1 |
| WarningType | Credential Security Warning |
| Functional Impact | No Observed Failure |

后续软件封装应采用安全的凭据管理机制，并避免在日志及版本控制仓库中暴露认证信息。

## 6.17 分析器耗时补充验证

| Analyzer | Duration |
|---|---:|
| Central Analyzer | 0s |
| Sonatype OSS Index Analyzer | 2s |
| Analysis Complete | 6s |

三组实验耗时对照：

| Metric | Direct Only | NVD Only | Combined Scan |
|---|---:|---:|---:|
| Input JARs | 7 | 44 | 44 |
| Central Analyzer | 0s | 345s | 0s |
| OSS Index Analyzer | Disabled | Disabled | 2s |
| Analysis Complete | 3s | 348s | 6s |

联合扫描成功执行 Central Analyzer 及 Sonatype OSS Index Analyzer。

Central Analyzer 耗时下降可能与之前扫描建立的查询缓存有关。

由于网络条件及缓存状态未经严格控制，该结果仅作为观察性性能数据，不作为严格性能基准。

## 6.18 数据库一致性补充验证

| Metric | NVD Baseline | Combined Scan | Status |
|---|---|---|---|
| EngineVersion | 13.0.1-SNAPSHOT | 13.0.1-SNAPSHOT | PASS |
| NVD API Last Checked | 2026-12-08T10:16:35+08 | 2026-12-08T10:16:35+08 | PASS |
| NVD API Last Modified | 2026-12-08T02:06:56Z | 2026-12-08T02:06:56Z | PASS |

两组实验的 NVD 数据源时间戳完全一致，满足本阶段数据一致性验收要求。

## 6.19 最终验收更新

| Test ID | Test Item | Actual Result | Status |
|---|---|---|---|
| OSS-03 | Warning Check | 1条凭据安全配置警告 | PASS |
| OSS-16 | Database Timestamp Validation | 完全一致 | PASS |
| OSS-17 | Analyzer Duration | Central 0s / OSS Index 2s / Total 6s | PASS |

本阶段待确认事项均已完成。

联合扫描成功引入 OSS Index 数据源，获得56个新增唯一CVE，并完整保留原有181个NVD CVE。

Final Status: PASS.

# Step 7：漏洞匹配正确性验证（Vulnerability Matching Validation）

## 7.1 实验目的

通过实际扫描结果与外部漏洞安全公告进行对照，验证 Dependency-Check 对软件组件、组件版本及漏洞编号的匹配能力。

本阶段主要验证：

- 已知漏洞正向匹配能力。
- 已修复漏洞负向排除能力。
- NVD 漏洞匹配正确性。
- OSS Index 补充漏洞匹配正确性。
- 组件身份识别与漏洞匹配之间的关系。
- Central Analyzer 异常情况下的潜在跨产品误报。
- 多数据源对漏洞信息的补充作用。

本阶段不执行漏洞利用测试，不修改项目源码，不重新执行完整扫描。

## 7.2 实验数据来源

| ScanType | Description |
|---|---|
| Baseline | Central Analyzer 正常的 NVD 基准扫描 |
| Combined | NVD + OSS Index 联合扫描 |
| Failed | Central Analyzer 查询异常的历史扫描 |

使用厂商安全公告、NVD 及 GitHub Security Advisories 作为外部漏洞适用性参考资料。

历史异常扫描仅用于研究组件身份识别与漏洞匹配差异，不作为正式漏洞检测基准。

## 7.3 样本分类标准

| Classification | Description |
|---|---|
| TP | 受影响组件版本被正确报告 |
| TN | 不受影响的组件版本未被报告 |
| FP | 不适用于目标组件的漏洞被报告 |
| FN | 适用于目标组件的漏洞未被报告 |
| Uncertain | 现有证据不足以确认漏洞适用性 |

本阶段采用针对性抽样，不采用随机抽样。

验证范围主要为软件包身份及版本适用性，不等同于实际运行环境中的漏洞可利用性。

## 7.4 实际漏洞验证结果

| TestID | Component | CVE | ScanType | Result |
|---|---|---|---|---|
| VM-01 | commons-collections 3.2 | CVE-2015-6420 | Baseline | TP |
| VM-02 | commons-collections 3.2 | CVE-2015-4852 | Combined | Uncertain |
| VM-03 | tomcat-embed-core 8.5.31 | CVE-2020-1938 | Baseline | TP |
| VM-04 | tomcat-embed-core 8.5.31 | CVE-2020-11996 | Baseline | TP |
| VM-05 | jackson-databind 2.8.11.1 | CVE-2020-25649 | Combined | TP |
| VM-06 | jackson-databind 2.8.11.1 | CVE-2017-7525 | Combined | TN |
| VM-07 | logback-core 1.1.11 | CVE-2024-12798 | Combined | TP |
| VM-08 | mysql-connector-java 8.0.8-dmr | CVE-2019-2435 | Failed | FP |
| VM-09 | mysql-connector-java 8.0.8-dmr | CVE-2021-3450 | Failed | FP |
| VM-10 | mysql-connector-java 8.0.8-dmr | CVE-2018-3258 | Combined | Uncertain |
| VM-11 | mysql-connector-java 8.0.8-dmr | CVE-2021-2471 | Combined | Uncertain |
| VM-12 | mysql-connector-java 8.0.8-dmr | CVE-2022-21363 | Combined | Uncertain |
| VM-13 | mysql-connector-java 8.0.8-dmr | CVE-2019-2435 | Combined | TN |
| VM-14 | mysql-connector-java 8.0.8-dmr | CVE-2021-3450 | Combined | TN |

上述分类依据组件身份、版本范围及实际报告匹配情况进行判定。

详细参考资料与判定依据记录于 vulnerability-matching-validation.csv。

## 7.5 样本分类统计

| ValidationResult | Count |
|---|---:|
| TP | 5 |
| TN | 3 |
| FP | 2 |
| FN | 0 |
| Uncertain | 4 |
| Total | 14 |

14条验证记录中，10条获得明确分类，4条由于适用性证据不足而保留为Uncertain。

## 7.6 分扫描组统计

| Metric | Baseline | Combined | Failed |
|---|---:|---:|---:|
| TP | 3 | 2 | 0 |
| TN | 0 | 3 | 0 |
| FP | 0 | 0 | 2 |
| FN | 0 | 0 | 0 |
| Uncertain | 0 | 4 | 0 |
| Total | 3 | 9 | 2 |

正常NVD扫描的3个正向验证样本均获得正确匹配。

联合扫描的9个验证样本中，2个属于TP，3个属于TN，4个属于Uncertain。

历史异常扫描中的两个针对性样本属于跨产品身份误匹配。

由于不同扫描组具有不同运行条件，且样本为人为选取，不将三组结果合并计算为整个工具的漏洞检测准确率。

## 7.7 MySQL Connector 组件识别对照

### 7.7.1 输入文件一致性

Component: mysql:mysql-connector-java

Version: 8.0.8-dmr

FailedSHA256:

82ec775169c218d871b6266655ae79209cdf7c2ac2318502008c2ec389fc8d55

SuccessfulSHA256:

82ec775169c218d871b6266655ae79209cdf7c2ac2318502008c2ec389fc8d55

SameSHA256: True

两次扫描报告记录的SHA256完全一致，说明目标JAR文件内容一致。

该结果排除了目标JAR文件变化对两次漏洞检测结果差异的影响。

### 7.7.2 漏洞识别结果变化

| Metric | Failed NVD | Baseline NVD | Combined |
|---|---:|---:|---:|
| NVD CVEs | 19 | 4 | 4 |
| OSS Index CVEs | 0 | 0 | 3 |
| Total CVEs | 19 | 4 | 7 |

Central Analyzer异常扫描中，MySQL Connector主报告记录关联19个NVD CVE。

Central Analyzer正常后，该组件的NVD CVE数量减少至4个。

启用OSS Index后，额外获得3个CVE。

### 7.7.3 CPE及PURL识别变化

| Identity Metric | Failed Scan | Successful Scan |
|---|---|---|
| CPE Count | 3 | 1 |
| PURL Availability | Unavailable | Available |
| Evidence Count | 27 | 43 |
| NVD Vulnerability Records | 19 | 4 |

成功扫描获得正确的Maven组件PURL，并增加组件识别Evidence。

同时，候选CPE范围缩小，漏洞报告数量发生变化。

上述结果表明组件身份识别与漏洞匹配结果之间存在关联，但尚不能确认Central Analyzer为造成差异的唯一因素。

## 7.8 被移除漏洞的产品分类

正常NVD扫描相比异常扫描，共移除15个MySQL Connector相关CVE。

根据漏洞描述中的原始产品信息分类：

| Original Product | CVE Count |
|---|---:|
| OpenSSL | 5 |
| Node.js | 4 |
| MySQL Connector/J | 4 |
| MySQL Connector/Python | 1 |
| Hibernate Validator | 1 |
| Total | 15 |

其中11个CVE的原始描述并非直接针对Connector/J产品。

本阶段不将这11个CVE全部认定为误报，而是选取具有明确产品归属证据的代表性样本进行验证。

## 7.9 跨产品误匹配验证

| CVE | Official Product | Reported Component | Failed Result | Combined Result |
|---|---|---|---|---|
| CVE-2019-2435 | Connector/Python | Connector/J | FP | TN |
| CVE-2021-3450 | Connector/C++ OpenSSL | Connector/J | FP | TN |

上述两个CVE在历史异常扫描中被报告至Connector/J组件，但在正常联合报告中未匹配至该组件。

按照独立软件包身份匹配的验证口径，两项异常扫描记录属于跨产品误匹配。

参考资料：

- https://www.oracle.com/security-alerts/cpujan2019verbose.html
- https://www.oracle.com/security-alerts/cpujul2021verbose.html

## 7.10 OSS Index 补充检测验证

以下三个CVE在异常NVD扫描中存在，在正常NVD扫描中不再报告，但在联合扫描中通过OSS Index重新出现。

| CVE | Failed NVD | Baseline NVD | OSS Index |
|---|---|---|---|
| CVE-2018-3258 | True | False | True |
| CVE-2021-2471 | True | False | True |
| CVE-2022-21363 | True | False | True |

官方漏洞描述均指向MySQL Connector/J产品。

但由于实际组件版本为8.0.8-dmr预发行版本，现有公告不足以完全确认其精确版本适用性。

因此三个验证样本均保留为Uncertain。

该实验说明漏洞数量减少不一定意味着检测准确性提升，同时也体现出多数据源检测对报告覆盖范围的补充作用。

## 7.11 MySQL JAR 内嵌组件检查

使用JDK提供的jar工具读取MySQL Connector JAR文件目录。

检查内容包括：

- OpenSSL相关文件名称。
- libssl及libcrypto。
- Node.js相关文件名称。
- Connector/Python相关名称。
- DLL、SO及DYLIB原生动态链接库。

实际结果：

| Metric | Actual Result |
|---|---:|
| JarExitCode | 0 |
| TotalJarEntries | 981 |
| SuspiciousEmbeddedEntries | 0 |

JAR文件目录读取成功，共获得981个文件条目。

未发现符合上述命名特征的文件。

该结果为跨产品误匹配分析提供补充证据，但不能完全排除其他形式的内嵌组件或外部运行时依赖。

## 7.12 负向验证

| Metric | Result |
|---|---|
| Component | jackson-databind |
| InstalledVersion | 2.8.11.1 |
| CVE | CVE-2017-7525 |
| FixedVersion in 2.8.x | 2.8.9 |
| ExpectedAffected | False |
| Detected | False |
| RecordCount | 0 |
| ValidationResult | TN |

当前Jackson Databind版本超出该特定漏洞的受影响范围。

联合扫描未报告该漏洞，符合负向验证预期。

## 7.13 实验产出

| File | Description | Rows |
|---|---|---:|
| vulnerability-matching-validation.csv | 漏洞适用性及匹配验证报告 | 14 |

CSV文件包含组件身份、实际版本、漏洞编号、扫描来源、检测状态、预期适用性、验证分类、参考资料及判断依据。

## 7.14 文件验收

| Metric | Actual Result | Status |
|---|---:|---|
| Exists | True | PASS |
| ExpectedRows | 14 | PASS |
| ActualRows | 14 | PASS |
| UniqueTestIDs | 14 | PASS |

全部14条验证记录均具有唯一测试编号。

CSV文件存在且记录数量符合预期。

## 7.15 功能验收

| TestID | TestItem | ActualResult | Status |
|---|---|---|---|
| MATCH-01 | Known Vulnerability Validation | TP Samples | PASS |
| MATCH-02 | Negative Vulnerability Validation | TN Samples | PASS |
| MATCH-03 | NVD Matching Validation | 3 TP | PASS |
| MATCH-04 | OSS Index Matching Validation | 2 TP | PASS |
| MATCH-05 | Historical False Positive Analysis | 2 FP | PASS |
| MATCH-06 | MySQL SHA256 Consistency | True | PASS |
| MATCH-07 | CPE Comparison | 3 to 1 | PASS |
| MATCH-08 | PURL Comparison | Available in Success | PASS |
| MATCH-09 | Evidence Comparison | 27 to 43 | PASS |
| MATCH-10 | Removed CVE Analysis | 15 CVEs | PASS |
| MATCH-11 | OSS Index Supplement Analysis | 3 CVEs | PASS |
| MATCH-12 | JAR Entry Inspection | 981 Entries | PASS |
| MATCH-13 | Suspicious Entry Inspection | 0 Matches | PASS |
| MATCH-14 | Sample Classification | 14 Records | PASS |
| MATCH-15 | CSV File Validation | 14 Rows | PASS |
| MATCH-16 | Unique TestID Validation | 14 | PASS |
| MATCH-17 | Original Suppression File Review | 未提供实际内容 | NOT VERIFIED |

## 7.16 实验限制

1. 验证样本采用针对性选择，不具有随机抽样代表性。
2. 无法据此推断Dependency-Check整体漏洞检测准确率。
3. 本阶段不进行实际漏洞利用测试。
4. 组件版本受漏洞影响不代表实际应用一定具有可利用条件。
5. 四条样本由于适用性证据不足，保留为Uncertain。
6. MySQL Connector预发行版本的漏洞适用性尚未完全确认。
7. JAR文件名称检查无法完全排除所有内嵌组件或外部依赖。
8. Central Analyzer、网络状态、缓存与组件匹配结果之间的具体因果关系尚未通过源码追踪或严格控制实验验证。
9. 原工程falsePositives.xml文件内容尚未完成审阅。
10. 未验证全部237个唯一CVE，不能据此确认完整报告不存在其他误报或漏报。

## 7.17 实验结论

本阶段完成14条针对性漏洞匹配验证记录。

验证结果包括5个TP、3个TN、2个FP及4个Uncertain，未在已确认样本中发现FN。

两个FP均来自历史Central Analyzer异常扫描中的跨产品匹配。

正常联合扫描中，这两个跨产品漏洞未再匹配至MySQL Connector/J组件。

MySQL Connector在正常扫描后获得更完整的组件身份识别Evidence及Maven PURL，同时CPE候选范围缩小。

OSS Index进一步补充了三个Connector/J相关CVE，但其预发行版本适用性仍需验证。

上述实验表明，SCA检测结果不仅受到漏洞数据源覆盖范围影响，也与软件组件身份识别及漏洞匹配机制有关。

在后续Dependency-Check软件封装中，应关注：

- 组件身份识别信息完整性。
- 分析器异常状态记录。
- 多漏洞数据源支持。
- 漏洞匹配依据展示。
- 潜在误报及不确定结果的人工复核机制。

核心漏洞匹配验证：PASS。

整体状态：PASS WITH LIMITATIONS。

## 7.18 原工程漏洞抑制文件验证

检查原工程提供的 falsePositives.xml 文件。

实际文件内容：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<suppressions xmlns="https://jeremylong.github.io/DependencyCheck/dependency-suppression.1.1.xsd">

</suppressions>
```

检查结果：

| Metric | Actual Result |
|---|---|
| Suppression File Exists | True |
| XML Structure | Valid |
| Suppression Rule Count | 0 |
| Project-defined Suppression Rules | None |
| Explicitly Applied in Experiment | False |
| Source Code Modified | False |

原工程的漏洞抑制配置文件未定义任何实际抑制规则。

因此，可以排除该文件中的自定义抑制规则导致MySQL Connector漏洞记录减少的可能性。

但本阶段尚未验证Dependency-Check内置抑制规则及其他内部匹配机制的具体影响。

## 7.19 最终验收更新

| TestID | TestItem | ActualResult | Status |
|---|---|---|---|
| MATCH-17 | Original Suppression File Review | 0 Rules | PASS |

本阶段全部计划检查项均已完成。

最终样本统计：

- Total Validation Records: 14
- True Positive: 5
- True Negative: 3
- False Positive: 2
- False Negative: 0
- Uncertain: 4

Functional Validation Status: PASS.

Final Status: PASS WITH LIMITATIONS.

保留四条适用性尚未完全确认的漏洞记录，不影响本阶段功能验证验收。

# Step 8：漏洞去重验证（Vulnerability Deduplication Validation）

## 8.1 实验目的

通过对Dependency-Check原始JSON报告进行标准化及分层去重，验证漏洞统计结果的唯一性、完整性及组件关联关系。

本阶段主要验证：

- 项目级唯一CVE统计。
- 组件级漏洞唯一性。
- 数据源级漏洞唯一性。
- 多组件漏洞关联关系。
- 去重结果完整性。
- 联合扫描前后的NVD组件级漏洞差异。
- Main与Related组件报告归并变化。

本阶段不执行额外CLI扫描，不更新数据库，不修改项目源码。

## 8.2 实验输入

| Input File | Description |
|---|---|
| dependency-check-report.json | NVD基准报告 |
| oss-index/dependency-check-report.json | NVD与OSS Index联合报告 |
| dependency-tree-comparison.csv | Gradle组件身份及依赖路径对照 |

实际输入数据：

| Metric | Actual Result |
|---|---:|
| BaselineMainRecords | 30 |
| CombinedMainRecords | 37 |
| BaselineVulnerabilityRecords | 271 |
| CombinedVulnerabilityRecords | 468 |
| DependencyTreeRows | 44 |

## 8.3 漏洞记录标准化

将Dependency-Check嵌套JSON结构转换为扁平化漏洞记录。

标准化记录包含：

- ScanType
- ComponentKey
- FileName
- SHA256
- GroupId
- ArtifactId
- Version
- DependencyType
- GradlePath
- CVE
- Source
- Severity
- PURL
- CPE
- RelatedFiles
- ProjectKey
- ComponentVulnKey
- SourceVulnKey

组件身份识别优先级：

1. Gradle解析的GroupId、ArtifactId与Version。
2. SHA256文件哈希。
3. 文件路径备用标识。

实际标准化结果：

| Metric | Actual Result |
|---|---:|
| BaselineRecords | 271 |
| CombinedRecords | 468 |
| NVDRecords | 412 |
| OSSIndexRecords | 56 |
| NonCVERecords | 0 |
| UnresolvedGAVRecords | 0 |

全部468条联合扫描漏洞记录均成功获得CVE及组件GAV标识。

## 8.4 漏洞去重模型

### 8.4.1 Project-level

ProjectKey = CVE

用于统计整个项目包含的唯一CVE数量。

### 8.4.2 Component-level

ComponentVulnKey = ComponentKey + CVE

用于保留不同组件与同一CVE之间的关联关系。

### 8.4.3 Source-level

SourceVulnKey = ComponentKey + CVE + Source

用于保留不同漏洞数据源与组件漏洞之间的关联关系。

## 8.5 项目级漏洞去重

| Metric | Actual Result |
|---|---:|
| OriginalRecords | 468 |
| ProjectUniqueCVEs | 237 |
| AdditionalProjectOccurrences | 231 |
| MultiComponentCVEs | 99 |
| MultiSourceCVEs | 0 |

联合扫描的468条漏洞记录归并为237个项目级唯一CVE。

额外项目级出现次数为231，占原始漏洞记录数量的49.36%。

这些额外记录不应直接认定为无效重复数据，因为同一CVE可能被报告至不同软件组件。

237个唯一CVE中，99个被报告至多个组件，占41.77%。

项目级去重结果用于展示项目漏洞总量，组件级记录用于保留具体组件关联关系。

## 8.6 多组件漏洞分布

代表性多组件CVE：

| CVE | RecordCount | ComponentCount | Source |
|---|---:|---:|---|
| CVE-2022-22965 | 7 | 7 | NVD |
| CVE-2022-22970 | 7 | 7 | NVD |
| CVE-2026-22745 | 7 | 7 | NVD |
| CVE-2026-59283 | 7 | 7 | NVD |
| CVE-2026-47891 | 7 | 7 | NVD |
| CVE-2026-47884 | 7 | 7 | NVD |
| CVE-2026-22741 | 7 | 7 | NVD |
| CVE-2026-22735 | 7 | 7 | NVD |
| CVE-2018-11039 | 7 | 7 | NVD |
| CVE-2026-59280 | 7 | 7 | NVD |

同一个CVE在最终报告中可能关联多个Spring Framework模块。

上述结果反映报告关联关系，不代表所有关联模块的实际漏洞适用性均已通过人工验证。

## 8.7 组件级漏洞去重

| Metric | Actual Result |
|---|---:|
| OriginalRecords | 468 |
| ComponentUniqueVulnerabilities | 468 |
| ComponentDuplicateRecords | 0 |
| MultiSourceComponentVulnerabilities | 0 |

以组件GAV与CVE作为联合去重键，获得468个唯一组件漏洞组合。

未发现相同组件与相同CVE的重复键。

因此，项目级去重时减少的231个出现次数，不属于本实验定义下的组件级重复键。

## 8.8 数据源级漏洞去重

| Metric | Actual Result |
|---|---:|
| OriginalRecords | 468 |
| SourceUniqueVulnerabilities | 468 |
| SourceDuplicateRecords | 0 |
| DuplicateSourceGroups | 0 |

以组件身份、CVE及Source作为联合去重键，获得468个唯一数据源级漏洞组合。

最终联合扫描报告不存在完全相同的组件、CVE及Source组合。

该结果仅验证最终报告的数据唯一性，不代表Dependency-Check内部跨数据源漏洞去重算法已经得到独立验证。

## 8.9 NVD组件级漏洞差异分析

启用OSS Index前后，NVD漏洞记录数量发生变化。

| Metric | Actual Result |
|---|---:|
| BaselineNVDRecords | 271 |
| CombinedNVDRecords | 412 |
| BaselineUniqueComponentKeys | 271 |
| CombinedUniqueComponentKeys | 412 |
| NewComponentKeys | 141 |
| RemovedComponentKeys | 0 |
| NewComponentRecords | 141 |
| RemovedComponentRecords | 0 |

联合扫描保留全部271个原有NVD组件漏洞键，并新增141个组件级漏洞键。

两组扫描的唯一NVD CVE集合均为181个，没有新增或消失的唯一NVD CVE。

因此，141条新增记录属于原有NVD CVE在更多主要组件报告记录中的出现。

## 8.10 新增NVD记录组件分布

| FileName | NewNVDRecords |
|---|---:|
| spring-webmvc-4.3.17.RELEASE.jar | 26 |
| spring-expression-4.3.17.RELEASE.jar | 26 |
| spring-tx-4.3.17.RELEASE.jar | 26 |
| spring-context-4.3.17.RELEASE.jar | 26 |
| spring-beans-4.3.17.RELEASE.jar | 26 |
| spring-boot-starter-1.5.13.RELEASE.jar | 9 |
| logback-classic-1.1.11.jar | 2 |
| Total | 141 |

全部新增NVD记录均能够对应至7个主要报告组件。

## 8.11 Main / Related组件结构变化

对44个实际输入JAR进行报告结构对照。

| BaselineRecordType | CombinedRecordType | Count |
|---|---|---:|
| Main | Main | 28 |
| Related | Related | 9 |
| Related | Main | 7 |
| Main | Related | 0 |
| Total | | 44 |

基准报告中，44个实际输入组件包含28个Main及16个Related组件。

联合报告中，44个实际输入组件包含35个Main及9个Related组件。

全部报告主记录数量分别为30及37，其中包含实际输入JAR范围之外的额外报告记录。

## 8.12 新增NVD记录与组件归并关系

| Component | BaselineMainComponent | StructureChange | NewNVDRecords |
|---|---|---|---:|
| spring-webmvc | spring-core | Related to Main | 26 |
| spring-expression | spring-core | Related to Main | 26 |
| spring-tx | spring-core | Related to Main | 26 |
| spring-context | spring-core | Related to Main | 26 |
| spring-beans | spring-core | Related to Main | 26 |
| spring-boot-starter | spring-boot | Related to Main | 9 |
| logback-classic | logback-core | Related to Main | 2 |
| Total | | | 141 |

全部141条新增NVD组件级漏洞记录均来自由Related转变为Main的组件。

该结果为联合扫描前后NVD漏洞记录数量变化提供报告结构层面的解释。

但由于本阶段未进行内部源码追踪及严格控制实验，因此不对OSS Index导致组件归并变化的具体内部机制进行确定性判断。

## 8.13 代表性CVE分析

Selected CVE: CVE-2026-59281

### Baseline

漏洞所属主要报告组件：

- spring-core-4.3.17.RELEASE.jar
- spring-web-4.3.17.RELEASE.jar

spring-core包含以下Related Dependencies：

- spring-aop
- spring-beans
- spring-context
- spring-expression
- spring-jdbc
- spring-tx
- spring-webmvc

### Combined

漏洞所属主要报告组件：

- spring-beans
- spring-context
- spring-core
- spring-expression
- spring-tx
- spring-web
- spring-webmvc

其中spring-tx包含两个Related Dependencies：

- spring-aop
- spring-jdbc

### CPE对照

两组报告中该代表性CVE对应的主要组件均具有相同的Spring Framework产品级CPE：

- cpe:2.3:a:pivotal_software:spring_framework:4.3.17:release:*:*:*:*:*:*
- cpe:2.3:a:springsource:spring_framework:4.3.17:release:*:*:*:*:*:*
- cpe:2.3:a:vmware:spring_framework:4.3.17:release:*:*:*:*:*:*

| Metric | Baseline | Combined |
|---|---:|---:|
| Unique CVE | 1 | 1 |
| Main Vulnerability Records | 2 | 7 |
| CPE Count | 3 | 3 |

该案例说明，在CVE及产品级CPE保持一致的情况下，组件归并关系变化可以伴随漏洞报告记录数量增加。

本案例仅用于验证报告结构变化，不对该CVE的实际模块适用性作出判定。

## 8.14 去重完整性验证

| Metric | Expected | Actual | Status |
|---|---:|---:|---|
| OriginalRecords | 468 | 468 | PASS |
| ProjectRecordSum | 468 | 468 | PASS |
| ComponentRecordSum | 468 | 468 | PASS |
| SourceRecordSum | 468 | 468 | PASS |
| MissingProjectCVEs | 0 | 0 | PASS |
| MissingComponentKeys | 0 | 0 | PASS |
| MissingSourceKeys | 0 | 0 | PASS |

三个层级的去重结果均满足原始漏洞记录计数及唯一键集合完整性要求。

未发现项目级CVE、组件级漏洞键及数据源级漏洞键丢失。

## 8.15 与Experiment-03横向对照

| Metric | Experiment-03 | Experiment-04 |
|---|---:|---:|
| Build Tool | Maven | Gradle |
| Input JARs | 88 | 44 |
| OriginalRecords | 485 | 468 |
| ProjectUniqueCVEs | 175 | 237 |
| ComponentUniqueVulnerabilities | 485 | 468 |
| SourceUniqueVulnerabilities | 485 | 468 |
| AdditionalProjectOccurrences | 310 | 231 |
| ComponentDuplicateRecords | 0 | 0 |
| SourceDuplicateRecords | 0 | 0 |
| BaselineNVDRecords | 124 | 271 |
| CombinedNVDRecords | 418 | 412 |
| NVDRecordDifference | 294 | 141 |
| NewNVDUniqueCVEs | 0 | 0 |
| LostNVDUniqueCVEs | 0 | 0 |

两个实验均验证了项目级、组件级与数据源级漏洞统计口径之间的区别。

两个实验的最终联合报告均未发现相同组件、CVE及Source的重复键。

两个实验均出现联合扫描NVD记录增加，但唯一NVD CVE集合保持不变的现象。

## 8.16 实验产出

| File | Description | ExpectedRows |
|---|---|---:|
| project-unique-vulnerabilities.csv | 项目级唯一CVE及关联组件 | 237 |
| component-unique-vulnerabilities.csv | 组件级唯一漏洞及来源 | 468 |
| vulnerability-deduplication-summary.csv | 三层去重及NVD差异汇总 | 12 |

最终CSV文件存在性及行数仍需补充验收。

## 8.17 功能验收

| TestID | TestItem | ActualResult | Status |
|---|---|---|---|
| DEDUP-01 | JSON Input Validation | 271 / 468 Records | PASS |
| DEDUP-02 | Vulnerability Normalization | 468 Records | PASS |
| DEDUP-03 | CVE Identity Validation | 0 Non-CVE | PASS |
| DEDUP-04 | Component GAV Resolution | 0 Unresolved | PASS |
| DEDUP-05 | Project-level Deduplication | 237 CVEs | PASS |
| DEDUP-06 | Component-level Deduplication | 468 Keys | PASS |
| DEDUP-07 | Source-level Deduplication | 468 Keys | PASS |
| DEDUP-08 | Component Duplicate Check | 0 | PASS |
| DEDUP-09 | Source Duplicate Check | 0 | PASS |
| DEDUP-10 | Multi-component CVE Analysis | 99 CVEs | PASS |
| DEDUP-11 | NVD Component Key Difference | 141 Added | PASS |
| DEDUP-12 | Removed NVD Component Keys | 0 | PASS |
| DEDUP-13 | Main/Related Structure Analysis | 7 Changed | PASS |
| DEDUP-14 | NVD Structure Association | 141 of 141 | PASS |
| DEDUP-15 | Representative CVE Analysis | 2 to 7 Records | PASS |
| DEDUP-16 | Project Key Integrity | 0 Missing | PASS |
| DEDUP-17 | Component Key Integrity | 0 Missing | PASS |
| DEDUP-18 | Source Key Integrity | 0 Missing | PASS |
| DEDUP-19 | Record Count Integrity | 468 at All Levels | PASS |
| DEDUP-20 | CSV File Validation | 待确认 | PENDING |

## 8.18 实验限制

1. 去重规则基于当前实验定义的CVE、GAV及Source字段。
2. 组件身份匹配主要使用已确认的唯一JAR文件名称与Gradle解析结果。
3. 项目级重复出现次数不代表无效漏洞记录。
4. 最终报告不存在重复键，不等于内部漏洞去重算法已经得到完整验证。
5. 未独立获取NVD和OSS Index的原始漏洞查询结果。
6. 未通过源码追踪确认组件归并变化的具体原因。
7. 组件级报告关联关系不代表对应模块的漏洞实际适用性均已经确认。
8. 数据完整性验收针对漏洞计数与唯一键集合，不代表所有原始JSON字段均在聚合CSV中完整保存。

## 8.19 实验结论

本阶段成功完成项目级、组件级及数据源级漏洞去重验证。

468条联合扫描漏洞记录归并为237个项目级唯一CVE，同时保留468个组件级漏洞键及468个数据源级漏洞键。

未发现组件级或数据源级重复键。

三个层级的去重结果均通过计数与唯一键集合完整性验证。

进一步分析发现，联合扫描新增的141条NVD组件级漏洞记录全部来自7个由Related转变为Main的组件。

代表性CVE分析显示，在产品级CPE及唯一CVE保持一致的情况下，组件报告归并关系变化伴随漏洞记录数量增加。

该实验为后续Dependency-Check软件封装提供以下设计依据：

- 项目级唯一漏洞统计。
- 组件级漏洞详情展示。
- 漏洞数据源关联保存。
- 组件身份及依赖路径关联。
- Main与Related组件关系展示。
- 漏洞去重后的数据完整性检查。

核心功能验收：PASS。

阶段状态：PASS WITH PENDING CSV CHECK。

### 9.20.9 Git历史参考数据检查

为进一步确认原始GitHub项目是否提供历史漏洞检测报告及标准漏洞清单，对本地Git仓库的当前文件树及可访问历史提交进行检查。

#### 当前Commit文件检查

```powershell
git ls-tree -r --name-only HEAD |
Select-String -Pattern "report|vulnerab|cve|readme|suppression|falsepositive|bom"
```

实际结果：

```text
falsePositives.xml
```

当前Commit的匹配文件中仅发现漏洞抑制配置文件，未发现完整漏洞检测报告、标准CVE清单或软件物料清单。

#### 历史报告文件检查

```powershell
git log --all --name-only --pretty=format: |
Sort-Object -Unique |
Select-String -Pattern "dependency-check-report|\.csv$|\.json$|\.html$|README"
```

实际结果：无匹配输出。

在当前本地可访问的Git历史记录中，未检索到符合上述文件名称特征的历史扫描报告、CSV分析结果或README文档。

#### Dependency-Check相关历史提交检查

```powershell
git log --all --oneline -i `
--grep="CVE|false positive|dependency.check" -E
```

实际结果：

| Commit | Commit Message |
|---|---|
| 5d7c8ae | Update dependency-checker |
| b3c1b40 | Update OWASP dependency check to 3.2.1 |
| eb3366c | Update OWASP dependency checker |
| 0769145 | Add dependency-check plugin |

Git历史记录表明，原始项目曾集成Dependency-Check插件，并进行过多次版本更新。

因此，该项目具有明确的Dependency-Check集成历史，适合作为本次基础SCA功能验证的测试工程。

但相关提交信息未提供具体漏洞检测数量及完整漏洞标准答案。

### 9.20.10 上游参考数据最终验收

| TestID | Validation Item | Actual Result | Status |
|---|---|---|---|
| UPSTREAM-01 | Original Dependency Declaration | 7 Direct Dependencies | PASS |
| UPSTREAM-02 | Resolved Runtime Dependency Comparison | 44 Runtime Dependencies | PASS |
| UPSTREAM-03 | Known Vulnerability Test Component | Commons Collections | PASS |
| UPSTREAM-04 | Potential False Positive Test Component | MySQL Connector/J | PASS WITH LIMITATIONS |
| UPSTREAM-05 | Original Suppression Configuration | 0 Rules | PASS |
| UPSTREAM-06 | Dependency-Check Integration History | 4 Matching Commits | PASS |
| UPSTREAM-07 | Current Repository Report Search | Completed | PASS |
| UPSTREAM-08 | Historical Report Search | Completed | PASS |
| UPSTREAM-09 | Historical Vulnerability Report Availability | Not Found | NOT AVAILABLE |
| UPSTREAM-10 | Complete Vulnerability Ground Truth | Not Found | NOT AVAILABLE |

### 9.20.11 最终参考验证结论

通过原始构建配置、项目作者注释及Git历史提交记录，确认Damn Vulnerable Spring Boot App具有Dependency-Check集成历史，并包含已知漏洞及潜在误报测试组件。

本实验成功复现原项目声明的7个直接运行时依赖，并进一步解析得到44个完整运行时依赖。

Commons Collections的漏洞检测结果符合原作者的CVE测试意图。

MySQL Connector/J的组件身份识别及跨产品误匹配实验结果支持原作者标注的FP测试场景，但无法确认具体误报CVE与作者历史观察结果完全一致。

在当前可访问的Git历史中，未找到完整的历史漏洞检测报告或真实漏洞标签集合。

因此，本实验采用以下多层参考验证方法：

1. 原始GitHub构建配置。
2. Gradle实际依赖解析结果。
3. 原作者已知漏洞及潜在误报标注。
4. 厂商安全公告及公开漏洞数据库。
5. Dependency-Check实际扫描报告。

上述参考资料能够支持依赖身份、代表性漏洞匹配及基础检测功能验证，但不足以对全部237个唯一CVE建立完整真实标签集合。

该限制不影响基础功能验收，但限制了对整体漏洞检测准确率及召回率的评价。

Upstream Reference Validation: PASS WITH LIMITATIONS.

Experiment-04 Final Status: PASS WITH LIMITATIONS.