# OWASP Dependency-Check：Spring PetClinic 完整 Maven 项目扫描实验

> 实验日期：2026-12-09｜实验目录：experiment-03｜文档状态：基础扫描及文件记录覆盖率已验证，部分验收项待补充

## 1. 项目背景与实验目的

现代 Java 应用通常依赖大量第三方开源组件。项目直接引入的组件还可能引入其他组件（传递依赖），因此仅检查源代码或直接依赖不足以了解软件供应链风险。软件成分分析（Software Composition Analysis，SCA）通过识别组件及其版本，并与公开漏洞数据匹配，帮助开发人员发现已知安全风险。

本实验使用 Spring 官方开源示例应用 Spring PetClinic，验证从 Maven 依赖解析、依赖文件收集、Dependency-Check CLI 扫描，到漏洞报告生成与结果核对的核心流程。Tomcat 只是预先选定的正确性验证样本，实际扫描对象是项目全部已解析的运行依赖，而非单个 Tomcat JAR。

任务要求（用户提供）：通过官方开源测试工程进行基础功能验证和核心流程测试，确保功能正确性和适配性。本文覆盖其中的 Maven 运行依赖扫描流程；不能据此宣布所有产品功能均已通过验收。

## 2. 实验环境与样本

| 项目 | 内容 |
| --- | --- |
| 操作系统 / 终端 | Windows 11 / PowerShell |
| 开发工具 | VS Code |
| Dependency-Check | 13.0.1-SNAPSHOT（前期源码构建记录） |
| Java | JDK 25.0.5（前期环境记录，本次 Maven 实际 JVM 待核对） |
| Maven | Wrapper 配置对应 3.9.7，实际运行版本待记录 |
| 漏洞数据库 | 本地 H2 / NVD 数据，前期已初始化 |
| 测试项目 | Spring PetClinic |
| 仓库 | https://github.com/spring-projects/spring-petclinic |
| Git Commit | `d8fcd11e677102a795326ef73df09b50a646f849` |
| 提交时间 | 2024-05-26 20:16:44 +0200 |
| 提交说明 | Upgrade to Maven 3.9.7 |
| 项目版本 | 3.3.0-SNAPSHOT |
| Spring Boot / Framework | 3.3.0 / 6.1.8 |
| 扫描范围 | compile + runtime 依赖，包括传递依赖 |
| 输出格式 | HTML、JSON、运行日志 |

本文采用实际存在的 `experiment-03` 路径，不要求重新创建 experiment-02 或移动项目。实验编号与早期规划不同，以实际目录为准。

## 20. 参考资料

- Spring PetClinic 固定提交：https://github.com/spring-projects/spring-petclinic/tree/d8fcd11e677102a795326ef73df09b50a646f849
- Dependency-Check：https://github.com/dependency-check/DependencyCheck
- CLI 参数：https://dependency-check.github.io/DependencyCheck/dependency-check-cli/arguments.html
- Maven dependency:tree：https://maven.apache.org/plugins/maven-dependency-plugin/tree-mojo.html
- Maven dependency:copy-dependencies：https://maven.apache.org/plugins/maven-dependency-plugin/copy-dependencies-mojo.html
- Apache Tomcat 安全公告：https://tomcat.apache.org/security-10.html
- NVD 目标漏洞：https://nvd.nist.gov/vuln/detail/CVE-2024-50379

本文依据本次对话中用户提供的 Git、Maven 和 PowerShell 实际输出整理。未直接读取用户本地 JSON、HTML 或日志文件；新增的核查、导出及对照命令均为可复现步骤，而不是已执行结果。

## NVD 基础漏洞扫描验收记录

### 1. 实验目的

验证 Dependency-Check 对 Spring PetClinic 完整运行时依赖的基础扫描、NVD 漏洞匹配、报告生成以及运行日志记录能力，并为后续依赖对照和 Sonatype OSS Index 对照实验建立基准数据。

### 2. 扫描环境及数据源

| 项目 | 实际结果 |
|---|---|
| 实验日期 | 2026-12-09 |
| Dependency-Check 版本 | 13.0.1-SNAPSHOT |
| 测试工程 | Spring PetClinic |
| 项目版本 | 3.3.0-SNAPSHOT |
| 扫描范围 | 完整运行时依赖 |
| 漏洞数据来源 | NVD |
| NVD API Last Checked | 2026-12-08T10:16:35+08 |
| NVD API Last Modified | 2026-12-08T02:06:56Z |
| NVD 漏洞记录 | 124 |
| OSS Index | 未启用 |

### 3. 基础扫描结果

| 指标 | 实际结果 |
|---|---:|
| 输入 JAR 数量 | 88 |
| 主要依赖记录 | 120 |
| 输入文件记录覆盖率 | 100% |
| 存在漏洞的主要依赖记录 | 10 |
| 漏洞记录总数 | 124 |
| 唯一 CVE 数量 | 109 |
| Critical | 29 |
| High | 51 |
| Medium | 39 |
| Low | 5 |
| ERROR 数量 | 0 |
| WARN 数量 | 5 |
| 整体分析耗时 | 544秒（9分04秒） |

### 4. 漏洞来源验证

通过解析 Dependency-Check JSON 报告，并按照 vulnerability.source 字段进行分组统计，确认本次实验的124条漏洞记录全部来自 NVD。

本次扫描结果可作为后续启用 Sonatype OSS Index 的对照基准。

### 5. 日志异常分析

本次扫描日志中共发现0条 ERROR 和5条 WARN。

| 警告类型 | 数量 | 影响 |
|---|---:|---|
| 缺少 npm lock file | 2 | npm 依赖检测可能存在漏报 |
| Bootstrap 缺少 node_modules | 1 | npm 相关分析受限 |
| Font Awesome 缺少 node_modules | 1 | npm 相关分析受限 |
| OSS Index 缺少认证凭证 | 1 | Sonatype 远程漏洞查询未执行 |

上述警告未阻止当前 NVD 基础漏洞扫描完成，但相关分析器的完整功能仍需单独验证。

### 6. 分析器执行耗时

| Analyzer | 耗时（秒） |
|---|---:|
| Archive Analyzer | 1 |
| File Name Analyzer | 0 |
| Jar Analyzer | 0 |
| Central Analyzer | 529 |
| Node Package Analyzer | 0 |
| Dependency Merging Analyzer | 0 |
| Hint Analyzer | 0 |
| Version Filter Analyzer | 0 |
| CPE Analyzer | 7 |
| False Positive Analyzer | 0 |
| NVD CVE Analyzer | 0 |
| RetireJS Analyzer | 2 |
| Vulnerability Suppression Analyzer | 0 |
| Known Exploited Vulnerability Analyzer | 0 |
| Dependency Bundling Analyzer | 0 |
| Unused Suppression Rule Analyzer | 0 |
| Analysis Complete | 544 |

Central Analyzer 耗时529秒，占整体分析时间约97.24%，是本次实验中最主要的耗时环节。

其具体耗时原因尚需结合网络查询、缓存及详细运行日志进一步分析。

日志中的0秒表示记录的整数秒耗时为0，不代表分析器未执行。

### 7. 功能测试验收

| 编号 | 测试项目 | 预期结果 | 实际结果 | 结论 |
|---|---|---|---|---|
| NVD-01 | CLI 基础运行 | 正常执行扫描 | 扫描完成 | PASS |
| NVD-02 | 本地漏洞数据库 | 能够查询漏洞 | 获得NVD漏洞记录 | PASS |
| NVD-03 | 批量依赖扫描 | 处理完整运行时依赖 | 输入88个JAR | PASS |
| NVD-04 | HTML 报告生成 | 生成有效报告 | 已生成 | PASS |
| NVD-05 | JSON 报告生成 | 正常生成并解析 | 已验证 | PASS |
| NVD-06 | 已知漏洞检测 | 检出CVE-2024-50379 | 成功检出 | PASS |
| NVD-07 | 漏洞来源验证 | 明确漏洞数据来源 | 124条均来自NVD | PASS |
| NVD-08 | 数据库信息读取 | 获得数据源时间信息 | 成功读取 | PASS |
| NVD-09 | 日志异常检查 | 无影响核心扫描的严重错误 | 0 ERROR，5 WARN | PASS |
| NVD-10 | 耗时记录 | 获取各分析器执行耗时 | 总分析耗时544秒 | PASS |

### 8. 实验限制

- 原始扫描退出码未记录。
- 输入文件记录覆盖率不等同于组件识别准确率或漏洞检测准确率。
- npm 相关分析受到缺少 lock file 和 node_modules 的限制。
- Sonatype OSS Index 因缺少认证凭证未启用。
- Central Analyzer 耗时较长，具体原因尚未完成定位。
- 当前测试仅验证 NVD 基础扫描流程，不代表全部 Analyzer 功能已经通过独立测试。

### 9. 实验结论

Dependency-Check 成功完成 Spring PetClinic 完整运行时依赖的基础扫描，并正常生成 HTML 和 JSON 检测报告。

本次实验共扫描88个 JAR，获得124条 NVD 漏洞记录，涉及109个唯一 CVE，并成功检测预设的已知漏洞 CVE-2024-50379。

运行日志中未发现 ERROR 级别记录，现有5条警告未阻止 NVD 基础扫描完成。

在当前自拟测试范围及验收标准下，NVD 基础漏洞扫描测试通过（PASS）。后续将开展依赖识别对照、依赖树对照、直接与传递依赖对照、OSS Index 功能测试、漏洞匹配及去重验证。

## 依赖识别对照 — SHA256 文件身份验证

### 实验目的

通过对比 Maven 收集的实际 JAR 文件与 Dependency-Check 报告中主要依赖及关联依赖记录的 SHA256，验证扫描报告中的文件身份一致性。

### 实验数据来源

- dependency-files.csv
- dependency-check-report.json

### 实验结果

| 指标 | 实际结果 |
|---|---:|
| 输入 JAR 数量 | 88 |
| 文件名匹配数量 | 88 |
| SHA256 匹配数量 | 88 |
| 缺失文件数量 | 0 |
| 缺少哈希记录数量 | 0 |
| 哈希不一致数量 | 0 |
| SHA256 匹配率 | 100% |

### 实验结论

全部88个输入 JAR 均能够在 Dependency-Check 的主要依赖记录或关联依赖记录中找到文件名及 SHA256 一致的对应记录。

SHA256 文件身份对照测试通过（PASS）。

该结果验证了输入文件与报告文件记录之间的内容一致性，但不代表 Maven 组件身份识别、CPE 匹配及漏洞检测准确率均达到100%。

详细对照结果保存在 dependency-hash-comparison.csv 中。

# Step 3：依赖识别对照实验

## 3.1 实验目的

验证 OWASP Dependency-Check 对 Spring PetClinic 完整运行时依赖的文件覆盖能力、文件身份识别能力以及 Maven 组件身份和版本识别能力。

通过 Maven 实际解析结果与 Dependency-Check 扫描报告进行对照，分析组件识别差异、关联依赖以及报告记录结构。

## 3.2 实验数据来源

| 文件名称 | 用途 |
|---|---|
| dependency-list.txt | Maven GAV 组件身份基准 |
| dependency-files.csv | 实际 JAR 文件及 SHA256 基准 |
| dependency-check-report.json | Dependency-Check 实际识别结果 |
| dependency-hash-comparison.csv | 文件身份对照结果 |
| dependency-comparison.csv | GAV/PURL 组件身份对照结果 |

## 3.3 实验方法

本次实验采用三个层次的依赖识别验证方法：

1. 文件名称对照：验证输入 JAR 是否存在对应的扫描报告记录。
2. SHA256 对照：验证报告记录与实际输入文件的内容一致性。
3. GAV/PURL 对照：验证 Maven 组件的 Group ID、Artifact ID 和 Version 是否与 Dependency-Check 识别的组件标识一致。

对照范围同时包含 Dependency-Check 的主要依赖记录（Main）和关联依赖记录（Related）。

对于关联依赖，不直接继承其所属主要组件的 PURL，以避免产生错误的组件身份匹配结果。

## 3.4 文件名称及 SHA256 对照结果

| 检查指标 | 实际结果 |
|---|---:|
| 输入 JAR 数量 | 88 |
| 文件名称匹配数量 | 88 |
| SHA256 匹配数量 | 88 |
| 文件缺失数量 | 0 |
| SHA256 不可用数量 | 0 |
| SHA256 不一致数量 | 0 |
| 文件名称覆盖率 | 100% |
| SHA256 匹配率 | 100% |

全部88个输入 JAR 均能够在主要依赖记录或关联依赖记录中找到文件名称及 SHA256 一致的对应记录。

文件名称及 SHA256 对照测试通过（PASS）。

## 3.5 Maven GAV/PURL 对照结果

将 Maven 解析得到的 Group ID、Artifact ID 和 Version 转换为预期 PURL，并在文件名称及 SHA256 一致的前提下，与 Dependency-Check 报告中的 Maven PURL 进行严格字符串对照。

| 匹配状态 | 数量 | 比例 |
|---|---:|---:|
| Match | 56 | 63.64% |
| PURLUnavailable | 32 | 36.36% |
| NeedsReview | 0 | 0% |
| FileUnmatched | 0 | 0% |
| BaselineUnresolved | 0 | 0% |
| 合计 | 88 | 100% |

全部输入组件的严格 PURL 匹配率为63.64%。

对于具有可用 Maven PURL 的56个输入组件，严格匹配率为100%。

剩余32个组件由于缺少可用的独立 Maven PURL，无法通过当前方法完成独立组件身份验证。

## 3.6 关联依赖分析

通过对未完全匹配组件进行分类，发现32个 PURLUnavailable 组件全部属于 Related 记录。

部分代表性关联关系如下：

| 关联依赖 | 所属主要组件 |
|---|---|
| spring-boot-starter-web-3.3.0.jar | spring-boot-3.3.0.jar |
| spring-boot-starter-actuator-3.3.0.jar | spring-boot-3.3.0.jar |
| spring-web-6.1.8.jar | spring-core-6.1.8.jar |
| spring-webmvc-6.1.8.jar | spring-core-6.1.8.jar |
| spring-context-6.1.8.jar | spring-core-6.1.8.jar |
| logback-classic-1.5.6.jar | logback-core-1.5.6.jar |
| log4j-to-slf4j-2.23.1.jar | log4j-api-2.23.1.jar |
| tomcat-embed-websocket-10.1.24.jar | tomcat-embed-core-10.1.24.jar |
| thymeleaf-spring6-3.1.2.RELEASE.jar | thymeleaf-3.1.2.RELEASE.jar |

上述关联组件均通过文件名称及 SHA256 验证，不属于输入文件缺失。

该现象可能与 Dependency-Check 的依赖归并机制有关，具体归并规则尚未通过源码分析确认。

Related 记录表示扫描报告中的组件关联关系，不等同于 Maven 依赖树中的直接或传递依赖关系。

## 3.7 额外依赖记录分析

本次实验输入88个 JAR，Dependency-Check 报告包含120条主要依赖记录。

报告记录数量与输入 JAR 数量存在差异，初步发现以下原因：

- 部分输入 JAR 被归入其他组件的关联依赖记录。
- JAR 内部的 JavaScript 文件及 package.json 等资源被进一步分析。
- 扫描报告可能包含归档内部资源产生的额外依赖记录。

额外主要依赖记录的精确数量及完整分类仍需进一步确认，不能直接将120减去88作为额外记录数量。

## 3.8 实验问题及解决方案

### Maven 依赖清单解析异常

问题现象：

首次执行 Maven GAV 提取脚本时，88个组件仅成功解析1个。

问题排查：

通过检查原始文本中的 ESC 控制字符，发现87行包含不可见控制字符。

解决方案：

在解析 Maven 依赖清单之前，清除 ANSI 控制序列，再提取 Group ID、Artifact ID、Version 和 Scope。

解决结果：

成功提取88个 Maven 组件，并完成后续 GAV/PURL 自动化对照。

后续其他 Maven 测试工程可复用该数据清理及解析流程。

## 3.9 功能测试验收

| 编号 | 测试内容 | 实际结果 | 验收结论 |
|---|---|---|---|
| DEP-01 | 输入文件覆盖验证 | 88/88 | PASS |
| DEP-02 | SHA256 文件身份验证 | 88/88 | PASS |
| DEP-03 | GAV/PURL 组件身份对照 | 56个匹配，32个缺少可用PURL | PARTIAL |
| DEP-04 | 组件版本一致性 | 56个确认一致，32个尚未独立验证 | PARTIAL |
| DEP-05 | 关联依赖追溯 | 32个待验证组件均可追溯至主要记录 | PASS |
| DEP-06 | 额外依赖记录分析 | 已完成初步分析 | PARTIAL |
| DEP-07 | 异常匹配结果分类 | 全部88个组件完成分类 | PASS |
| DEP-08 | 自动化对照结果导出 | 已执行CSV导出 | PASS |

## 3.10 实验限制

- 文件名称及 SHA256 匹配不代表组件身份和漏洞识别完全正确。
- 严格 PURL 匹配率不能直接作为 Dependency-Check 整体依赖识别准确率。
- 32个关联组件缺少可用的独立 Maven PURL，尚无法验证其独立组件身份。
- 依赖归并机制的具体实现规则尚未通过源码验证。
- 额外依赖记录尚未完成逐项分类。
- 本阶段不涉及漏洞匹配准确率及 Maven 依赖树正确性验证。

## 3.11 实验结论

本次实验完成了 Spring PetClinic 全部88个运行时依赖组件的自动化文件身份及 GAV/PURL 对照。

Dependency-Check 对输入 JAR 的文件记录覆盖率及 SHA256 匹配率均达到100%。

其中56个组件的 Maven PURL 完全一致，剩余32个组件均属于关联依赖记录，缺少可用于独立验证的 Maven PURL。

在具有可用 Maven PURL 的输入组件中，未发现严格 PURL 不匹配的情况。

本阶段自动化对照实验已完成，文件身份验证通过（PASS），完整组件身份验证部分通过（PARTIAL）。

后续将继续开展 Maven 依赖树对照、直接与传递依赖对照、Sonatype OSS Index 功能验证、漏洞匹配及漏洞去重实验。

# Step 4：依赖树对照实验

## 4.1 实验目的

验证 Maven 依赖树与实际收集的运行时依赖之间的一致性，并建立 Maven 组件引入路径与 Dependency-Check 扫描报告之间的对应关系。

本阶段主要验证：

- Maven 依赖树节点覆盖情况。
- 直接依赖及纯传递依赖分类。
- Maven 组件引入路径。
- 依赖树节点与 Dependency-Check 扫描记录的对应关系。
- Maven 依赖关系与 Dependency-Check 关联记录之间的区别。

## 4.2 实验数据来源

| 文件 | 用途 |
|---|---|
| dependency-tree.txt | 原始 Maven Runtime 依赖树 |
| dependency-tree-verbose.txt | 重复及冲突节点排查 |
| dependency-tree-full.txt | 不限制 Scope 的完整依赖树 |
| dependency-files.csv | 实际输入 JAR 及依赖类型基准 |
| dependency-comparison.csv | GAV/PURL 组件身份对照结果 |
| dependency-check-report.json | 原始漏洞扫描报告 |
| dependency-tree-comparison.csv | 最终依赖树对照结果 |

## 4.3 实验方法

1. 使用 Maven dependency:tree 生成项目依赖树。
2. 清理 Maven 文本输出中的 ANSI 控制序列。
3. 根据依赖树缩进及节点坐标提取组件名称、版本、层级、父节点和引入路径。
4. 使用实际输入 JAR 及 Maven GAV 基准筛选本次实验所需的运行时组件。
5. 根据依赖深度区分直接依赖及纯传递依赖。
6. 将依赖树节点与 Step 3 生成的组件身份对照结果进行整合。
7. 选取代表性组件验证引入路径及 Dependency-Check 报告记录。
8. 导出结构化依赖树对照结果。

## 4.4 依赖树节点差异排查

### 问题现象

原始 Maven Runtime 依赖树仅成功解析80个唯一组件，与实际收集的88个 JAR 存在8个节点差异。

| 缺失组件 | 版本 |
|---|---|
| jackson-annotations | 2.17.1 |
| jackson-core | 2.17.1 |
| jackson-databind | 2.17.1 |
| jackson-module-parameter-names | 2.17.1 |
| spring-boot | 3.3.0 |
| spring-boot-autoconfigure | 3.3.0 |
| spring-core | 6.1.8 |
| spring-jcl | 6.1.8 |

### 排查过程

首先检查原始依赖树及清理 ANSI 控制字符后的文本，未找到上述8个组件的完整坐标。

随后生成 Verbose Runtime 依赖树，检查重复依赖省略及版本冲突信息。

结果显示：

- 7个目标组件存在 omitted for duplicate 记录。
- 7个组件合计存在26个重复省略节点。
- 上述7个组件均未找到有效节点。
- spring-jcl 未出现在该 Verbose Runtime 依赖树中。

### 解决方案

移除 dependency:tree 命令中的 -Dscope=runtime 参数，生成不限制 Scope 的完整依赖树。

随后根据实际输入 JAR、Maven GAV 基准及依赖范围重新筛选组件。

### 修复结果

| 指标 | 修复前 | 修复后 |
|---|---:|---:|
| 依赖树解析节点 | 80 | 88 |
| 唯一 JAR 数量 | 80 | 88 |
| 缺失目标组件 | 8 | 0 |
| 节点数量覆盖比例 | 90.91% | 100% |

取消 Scope 过滤后成功找回全部8个目标组件。

实验确认原始依赖树生成方式影响了节点展示的完整性，但具体 Maven 内部实现机制尚未通过源码分析确认。

该问题不属于 Dependency-Check 输入文件漏检。

## 4.5 依赖类型统计

| 依赖类型 | 数量 | 占比 |
|---|---:|---:|
| Direct | 14 | 15.91% |
| Transitive-only | 74 | 84.09% |
| 合计 | 88 | 100% |

直接依赖与纯传递依赖的逐项分类一致性仍需通过 dependency-files.csv 进行最终核对。

## 4.6 依赖树与 DC 组件身份对照

| 依赖类型 | Match | PURLUnavailable | 合计 | 严格 PURL 匹配率 |
|---|---:|---:|---:|---:|
| Direct | 10 | 4 | 14 | 71.43% |
| Transitive-only | 46 | 28 | 74 | 62.16% |
| 合计 | 56 | 32 | 88 | 63.64% |

全部88个依赖树组件均获得 Step 3 中对应的组件身份对照结果。

其中56个组件具有严格一致的 Maven PURL，32个组件缺少可用的独立 Maven PURL。

未发现 MissingComparison 或 AmbiguousComparison 状态。

严格 PURL 匹配率不等同于软件整体依赖识别准确率。

## 4.7 代表性组件引入路径验证

### Case 1：Tomcat

Maven 引入路径：

Spring PetClinic
→ spring-boot-starter-web:3.3.0
→ spring-boot-starter-tomcat:3.3.0
→ tomcat-embed-core:10.1.24

| 检查内容 | 实际结果 |
|---|---|
| DependencyType | Transitive-only |
| DCRecordType | Main |
| DCMainComponent | tomcat-embed-core-10.1.24.jar |
| Status | Match |

成功建立 Tomcat 传递依赖引入路径与 Dependency-Check 组件记录之间的对应关系。

### Case 2：Spring Web

Maven 引入路径：

Spring PetClinic
→ spring-boot-starter-web:3.3.0
→ spring-web:6.1.8

| 检查内容 | 实际结果 |
|---|---|
| DependencyType | Transitive-only |
| DCRecordType | Related |
| DCMainComponent | spring-core-6.1.8.jar |
| Status | PURLUnavailable |

Spring Web 在 Maven 依赖树中的父节点为 spring-boot-starter-web，而在 Dependency-Check 报告中被关联至 spring-core。

该案例说明 Maven 依赖引入关系与 Dependency-Check 关联记录不是同一种关系。

### Case 3：PostgreSQL

Maven 引入路径：

Spring PetClinic
→ org.postgresql:postgresql:42.7.3

| 检查内容 | 实际结果 |
|---|---|
| DependencyType | Direct |
| DCRecordType | Main |
| DCMainComponent | postgresql-42.7.3.jar |
| Status | Match |

成功建立项目直接依赖与 Dependency-Check 主要组件记录之间的对应关系。

## 4.8 功能测试验收

| 编号 | 测试项目 | 实际结果 | 结论 |
|---|---|---|---|
| TREE-01 | Maven TXT 依赖树生成 | 成功生成 | PASS |
| TREE-02 | 依赖树节点解析 | 成功解析88个节点 | PASS |
| TREE-03 | 实际依赖集合覆盖 | 88个唯一组件与输入基准对应 | PASS |
| TREE-04 | 直接与传递依赖分类 | 14个直接、74个纯传递 | 待最终逐项核对 |
| TREE-05 | 代表性组件引入路径 | 3个案例成功提取 | PASS |
| TREE-06 | DC 报告记录追溯 | 88个组件均有对应对照结果 | PASS |
| TREE-07 | PURL 组件身份验证 | 56个匹配、32个不可用 | PARTIAL |
| TREE-08 | Maven 与 DC 关联关系分析 | 已明确两种关系的区别 | PASS |
| TREE-09 | CSV 对照结果生成 | 成功生成88条记录 | PASS |

## 4.9 实验产出

最终生成 dependency-tree-comparison.csv，共包含88条组件对照记录。

该文件包含以下核心信息：

- Maven GAV 组件坐标。
- 组件依赖范围及依赖深度。
- 直接依赖或纯传递依赖分类。
- Maven 父节点及引入路径。
- Dependency-Check 记录类型。
- Dependency-Check 所属主要组件。
- 预期及实际 PURL。
- 组件身份匹配状态。

## 4.10 实验限制

- 本次实验使用 Maven 生成依赖树，并与 Dependency-Check CLI 文件扫描结果进行整合。
- 当前实验未证明 Dependency-Check CLI 具备独立生成完整 Maven 依赖树的能力。
- 普通 Maven 依赖树展示的是经过依赖处理后的树结构，不保证包含组件的全部可能引入路径。
- Related 记录不等同于 Maven 传递依赖关系。
- 32个关联组件缺少可用于独立验证的 Maven PURL。
- Maven Scope 过滤导致原始树节点差异的具体内部实现机制尚未确认。

## 4.11 实验结论

本阶段成功解决原始 Maven 依赖树缺少8个组件的问题，将可对照节点数量由80恢复至88。

通过依赖树解析及组件身份对照，成功建立14个直接依赖和74个纯传递依赖与 Dependency-Check 扫描结果之间的对应关系。

代表性 Tomcat、Spring Web 及 PostgreSQL 案例均成功提取 Maven 引入路径及对应的 Dependency-Check 报告记录。

依赖树解析、报告记录追溯及结构化对照功能验证通过。

完整组件身份验证仍保留 PARTIAL 结论，直接与传递依赖的逐项分类一致性待最终核对。

后续将开展直接依赖扫描与完整运行时依赖扫描的对照实验。

# Step 5：直接依赖与完整依赖扫描对照实验

## 5.1 实验目的

验证不同依赖扫描范围对 Dependency-Check 组件识别及漏洞检测结果的影响，分析仅扫描直接依赖可能存在的安全检测覆盖不足问题，并通过 Maven 依赖树追溯完整扫描额外发现的漏洞记录。

## 5.2 实验设计

本阶段设置两组对照实验。

| 实验项目 | 实验 A | 实验 B |
|---|---|---|
| 扫描类型 | Direct | Full |
| 输入目录 | target/direct-dependencies | target/all-dependencies |
| 输入 JAR 数量 | 14 | 88 |
| 直接依赖 | 14 | 14 |
| 纯传递依赖 | 0 | 74 |
| Dependency-Check 版本 | 13.0.1-SNAPSHOT | 13.0.1-SNAPSHOT |
| 数据库更新 | --noupdate | --noupdate |
| 报告格式 | HTML、JSON | HTML、JSON |

实验复用 Step 2 完整依赖扫描结果，仅新增直接依赖扫描。

两组实验使用相同的本地数据库路径，实际数据源及数据库时间戳一致性仍需根据报告进行最终核对。

## 5.3 实验方法

1. 检查直接依赖输入目录及 JAR 数量。
2. 使用 Dependency-Check CLI 执行直接依赖扫描。
3. 分别读取直接依赖及完整依赖扫描的 JSON 报告。
4. 使用统一 PowerShell 函数统计组件记录、漏洞记录及严重程度。
5. 提取两组扫描中的唯一 CVE 集合。
6. 对比共同 CVE、完整扫描独有 CVE 及直接扫描独有 CVE。
7. 计算直接依赖扫描相对于完整扫描的 CVE 覆盖率。
8. 结合 Step 4 依赖树对照结果，追溯完整扫描独有漏洞记录对应的组件及引入路径。
9. 导出结构化实验对照数据。

## 5.4 扫描结果统计

| 指标 | Direct | Full | Difference |
|---|---:|---:|---:|
| InputJars | 14 | 88 | 74 |
| MainRecords | 75 | 120 | 45 |
| VulnerableRecords | 4 | 10 | 6 |
| VulnerabilityRecords | 23 | 124 | 101 |
| UniqueCVEs | 9 | 109 | 100 |
| Critical | 3 | 29 | 26 |
| High | 13 | 51 | 38 |
| Medium | 7 | 39 | 32 |
| Low | 0 | 5 | 5 |

主要依赖记录数量与输入 JAR 数量不完全一致，原因可能涉及归档文件内部资源分析及组件记录归并等处理机制。

因此，MainRecords 不应直接作为实际 Maven JAR 数量使用。

## 5.5 CVE 集合对照

根据唯一 CVE 数量及相对覆盖率计算结果，得到以下数据。

| 指标 | 数量 |
|---|---:|
| Direct CVEs | 9 |
| Full CVEs | 109 |
| Common CVEs | 9 |
| Full-only CVEs | 100 |
| Direct-only CVEs | 0 |

其中集合交集数量根据已输出的8.26%覆盖率及109个完整扫描唯一 CVE 推算。

直接依赖扫描相对 CVE 覆盖率：

9 / 109 × 100% = 8.26%

完整扫描独有 CVE 比例：

100 / 109 × 100% = 91.74%

完整依赖扫描检出的唯一 CVE 数量约为直接依赖扫描的12.11倍。

该覆盖率仅表示两组扫描报告之间的相对覆盖情况，不代表针对全部真实漏洞的检测召回率。

## 5.6 完整扫描独有漏洞记录分析

通过关联 dependency-tree-comparison.csv，成功提取100条完整扫描独有 CVE 对应的主要组件漏洞记录。

### 依赖类型分布

| DependencyType | Count |
|---|---:|
| Direct | 0 |
| Transitive-only | 100 |
| Unresolved | 0 |
| Total | 100 |

全部100条记录均归属于纯传递依赖的主要组件记录。

### 组件分布

| Component | Version | Records |
|---|---|---:|
| tomcat-embed-core | 10.1.24 | 56 |
| spring-core | 6.1.8 | 35 |
| jackson-databind | 2.17.1 | 4 |
| log4j-api | 2.23.1 | 3 |
| thymeleaf | 3.1.2.RELEASE | 2 |
| Total | | 100 |

Tomcat Embed Core 与 Spring Core 合计占完整扫描独有漏洞记录的91%。

上述统计表示漏洞在 Dependency-Check 主要报告记录中的归属情况，不代表对应组件的全部漏洞均已经过独立有效性验证。

## 5.7 代表性传递依赖案例

以 tomcat-embed-core 为例，其 Maven 引入路径为：

Spring PetClinic
→ spring-boot-starter-web:3.3.0
→ spring-boot-starter-tomcat:3.3.0
→ tomcat-embed-core:10.1.24

tomcat-embed-core 属于纯传递依赖，不在直接依赖 JAR 输入集合中。

完整依赖扫描额外发现56条归属于 tomcat-embed-core 主要记录的漏洞记录。

该案例说明，仅扫描直接依赖文件无法充分覆盖项目实际运行时引入的全部组件及相关漏洞。

## 5.8 漏洞记录数量差异

完整依赖扫描与直接依赖扫描的漏洞记录总数相差101条。

完整扫描独有 CVE 对应100条漏洞记录。

这说明漏洞记录总数差异与唯一 CVE 集合差异不是同一个统计指标。

共同 CVE 的记录数量及组件归属变化将在后续漏洞去重实验中进一步分析。

## 5.9 实验产出

| 文件 | 用途 |
|---|---|
| direct-only/dependency-check-report.html | 直接依赖 HTML 扫描报告 |
| direct-only/dependency-check-report.json | 直接依赖 JSON 扫描报告 |
| direct-only/scan.log | 直接依赖扫描日志 |
| scan-scope-comparison.csv | 两组扫描整体指标对照 |
| full-only-vulnerabilities.csv | 完整扫描独有漏洞及 Maven 引入路径 |

## 5.10 功能验收

| ID | Test Item | Result | Status |
|---|---|---|---|
| SCOPE-01 | 直接依赖输入验证 | 14个 JAR | PASS |
| SCOPE-02 | 直接依赖扫描 | 成功获得报告数据 | PASS |
| SCOPE-03 | 完整依赖扫描对照 | 88个 JAR | PASS |
| SCOPE-04 | 扫描统计对照 | 已完成两组统计 | PASS |
| SCOPE-05 | 唯一 CVE 对照 | 相对覆盖率8.26% | PASS |
| SCOPE-06 | 额外漏洞组件追溯 | 100条记录均关联到纯传递依赖 | PASS |
| SCOPE-07 | 数据源及日志一致性 | 尚未完成最终核对 | PENDING |
| SCOPE-08 | CSV 实验产出 | 已生成两份对照文件 | PASS |

## 5.11 实验限制

- 完整扫描结果仅作为本次对照实验的参考基准，并非真实漏洞全集。
- 尚未完成全部漏洞匹配准确性的独立验证。
- Dependency-Check 的主要记录与关联记录可能存在组件归并现象。
- 扫描耗时可能受到缓存、网络环境及分析器执行情况影响。
- 数据源时间戳、退出码及日志统计尚需完成最终核对。

## 5.12 实验结论

本次实验成功完成14个直接依赖与88个完整运行时依赖之间的扫描范围对照。

直接依赖扫描发现23条漏洞记录及9个唯一 CVE，完整依赖扫描发现124条漏洞记录及109个唯一 CVE。

直接依赖扫描相对于完整依赖扫描的 CVE 覆盖率仅为8.26%。

完整扫描独有的100条漏洞记录全部归属于纯传递依赖的主要组件记录。

实验结果表明，完整运行时依赖扫描能够显著扩大本项目的软件成分分析覆盖范围。

在后续 Dependency-Check 封装及功能开发过程中，应充分考虑直接依赖、传递依赖及漏洞结果追溯能力。

本阶段核心功能验证完成，最终日志及数据源一致性核对待补充。

# Step 6：OSS Index 多数据源漏洞检测实验

## 6.1 实验目的

验证 Dependency-Check 的 Sonatype OSS Index Analyzer 功能，包括新版 Sonatype Guide PAT 认证、在线漏洞数据查询、多数据源漏洞检测及结果整合能力。

通过对照 NVD 基准扫描结果，分析启用 OSS Index 对漏洞检测范围、漏洞记录数量及组件报告结构的影响。

## 6.2 实验环境

| 项目 | 配置 |
|---|---|
| 测试工程 | Spring PetClinic |
| Dependency-Check | 13.0.1-SNAPSHOT |
| 完整运行时依赖 | 88个 JAR |
| 本地漏洞数据 | NVD |
| 在线漏洞数据 | Sonatype OSS Index |
| 认证机制 | Sonatype Guide PAT |
| 数据库更新 | --noupdate |
| 报告格式 | HTML、JSON |

## 6.3 CLI 参数验证

通过 --advancedHelp 确认当前版本支持以下参数：

| 参数 | 用途 |
|---|---|
| --ossIndexPassword | 设置 Sonatype Guide PAT |
| --ossIndexUsername | 旧版认证用户名，已弃用 |
| --ossIndexUrl | 指定 API 地址 |
| --disableOssIndex | 禁用 OSS Index Analyzer |
| --disableOssIndexCache | 禁用查询缓存 |
| --ossIndexCacheValidForHours | 设置缓存有效时间 |
| --ossIndexRemoteErrorWarnOnly | 控制远程查询错误处理 |

实验确认当前版本已支持 Sonatype Guide PAT 认证，不需要修改或重新编译 Dependency-Check 源码。

## 6.4 认证问题排查

### 问题一：Guide 网页请求失败

获取认证凭证过程中，Sonatype Guide 网页出现 Failed to fetch 提示。

该问题属于外部服务访问或网页请求问题，具体网络原因未确认。

### 问题二：认证凭证格式错误

首次运行单组件扫描时，出现以下日志：

`Sonatype OSS Index Analyzer disabled due to missing credentials.`

分析器已正常加载，但由于认证凭证未被正确识别，最终跳过 OSS Index 分析。

通过检查 PowerShell Token 变量及 PAT 前缀，发现原始输入不符合 Sonatype Guide PAT 格式要求。

重新获取并输入完整 PAT 后，通过格式检查。

### 异常处理验证

实验确认缺少可识别认证凭证时，Dependency-Check 能够禁用 OSS Index Analyzer，并继续执行其他分析流程。

## 6.5 PostgreSQL 单组件验证

选取 postgresql-42.7.3.jar 作为认证及数据输出测试组件。

| 指标 | 实际结果 |
|---|---:|
| 输入 JAR | 1 |
| NVD 漏洞记录 | 1 |
| OSSINDEX 漏洞记录 | 8 |
| 漏洞记录合计 | 9 |

成功获得 OSSINDEX 来源的漏洞记录，证明该分析器能够参与漏洞检测并输出对应结果。

## 6.6 完整依赖多数据源扫描

使用与 NVD 基准实验相同的88个运行时依赖 JAR，启用 OSS Index Analyzer，执行完整依赖扫描。

实验报告保存在独立的 oss-index 目录中，避免覆盖原有 NVD 基准报告。

## 6.7 三组扫描结果对照

| 指标 | Direct NVD | Full NVD | Full NVD+OSSINDEX |
|---|---:|---:|---:|
| 输入 JAR | 14 | 88 | 88 |
| 主要依赖记录 | 75 | 120 | 133 |
| NVD 漏洞记录 | 23 | 124 | 418 |
| OSSINDEX 漏洞记录 | 0 | 0 | 67 |
| 漏洞记录总数 | 23 | 124 | 485 |
| NVD 唯一 CVE | 9 | 109 | 109 |
| OSSINDEX 唯一 CVE | 0 | 0 | 66 |
| 项目级唯一 CVE | 9 | 109 | 175 |

## 6.8 多数据源漏洞集合分析

| 指标 | 数量 |
|---|---:|
| NVD-only CVEs | 109 |
| OSSINDEX-only CVEs | 66 |
| Common CVEs | 0 |
| Combined Unique CVEs | 175 |

OSSINDEX 相对 CVE 数量增益：

66 / 109 × 100% = 60.55%

启用 OSS Index 后，本次实验报告额外获得66个 NVD 基准扫描未报告的 CVE。

最终报告中的 NVD 与 OSSINDEX CVE 集合没有交集。

该结果仅代表经过 Dependency-Check 分析及整合后的报告数据，不代表两个原始漏洞数据库不存在共同漏洞。

## 6.9 NVD 漏洞记录增长现象

启用 OSS Index 后，NVD 漏洞记录数量出现明显变化。

| 指标 | 启用前 | 启用后 |
|---|---:|---:|
| MainRecords | 120 | 133 |
| NVDRecords | 124 | 418 |
| NVDUniqueCVEs | 109 | 109 |

NVD 漏洞记录增加294条，增长237.10%。

使用 Compare-Object 对比两次扫描的 NVD CVE 集合，未发现集合差异。

部分相同 CVE 在完整多数据源报告中出现7次。

该现象可能涉及组件识别、组件归并及漏洞记录归属变化，具体原因尚未确认，将在 Step 8 漏洞去重实验中进一步分析。

不能直接将全部294条新增记录判定为冗余记录。

## 6.10 日志分析

本次完整多数据源扫描提供的日志中出现5条警告。

| 警告类型 | 数量 |
|---|---:|
| 命令行传递认证凭证 | 1 |
| 缺少 npm lock 文件 | 2 |
| 缺少 node_modules | 2 |
| ERROR（已检查日志输出） | 0 |

OSS Index Analyzer 正常完成执行，未在已提供日志中发现认证失败及远程请求错误。

命令行凭证警告属于安全配置建议，不影响本次功能验证。

npm 相关警告涉及 JAR 内嵌的 JavaScript 资源，可能导致 JavaScript 依赖检测不完整。

## 6.11 性能观察

| 指标 | Full NVD | Full NVD+OSSINDEX |
|---|---:|---:|
| 输入 JAR | 88 | 88 |
| 整体分析耗时 | 544秒 | 13秒 |
| OSS Index Analyzer 耗时 | 未执行 | 8秒 |

本次多数据源扫描分析耗时低于此前的 NVD 基准扫描。

该现象可能与查询缓存及网络环境有关，尚未开展严格的冷缓存与热缓存对照实验，因此不作为性能提升结论。

## 6.12 实验产出

| 文件 | 用途 |
|---|---|
| oss-index-test/dependency-check-report.json | 单组件测试报告 |
| oss-index-test/dependency-check-report.html | 单组件可视化报告 |
| oss-index/dependency-check-report.json | 完整多数据源扫描报告 |
| oss-index/dependency-check-report.html | 完整多数据源可视化报告 |
| oss-index/scan.log | 完整扫描日志 |
| multi-source-scan-comparison.csv | 三组扫描结果对照 |
| vulnerability-source-comparison.csv | CVE 数据来源及记录次数对照 |

CSV 文件的最终记录数量应分别为3条及175条，需在归档前确认。

## 6.13 功能测试验收

| ID | Test Item | Result | Status |
|---|---|---|---|
| OSS-01 | CLI 参数支持 | 支持新版 PAT | PASS |
| OSS-02 | Analyzer 加载 | 正常 | PASS |
| OSS-03 | 缺少凭证异常处理 | 自动禁用分析器 | PASS |
| OSS-04 | PAT 格式验证 | 通过 | PASS |
| OSS-05 | 单组件测试 | 8条 OSSINDEX 记录 | PASS |
| OSS-06 | 完整依赖测试 | 67条 OSSINDEX 记录 | PASS |
| OSS-07 | 多数据源对照 | 175个唯一 CVE | PASS |
| OSS-08 | NVD 集合一致性 | 109个 CVE 完全一致 | PASS |
| OSS-09 | CVE 数量增益 | 60.55% | PASS |
| OSS-10 | Analyzer 执行日志 | 正常完成 | PASS |
| OSS-11 | CSV 对照文件归档 | 待确认记录数量 | PENDING |

## 6.14 后续优化建议

- 使用安全的认证凭证配置方式，避免在命令行及日志中暴露 Token。
- 封装阶段增加 OSS Index 启用及禁用选项。
- 增加认证失败及网络异常提示。
- 支持漏洞数据来源分类统计。
- 支持项目级及组件级漏洞去重。
- 进一步验证组件归并机制对漏洞记录数量的影响。
- 对 JavaScript 依赖检测完整性开展独立验证。

## 6.15 实验结论

本阶段成功完成 Sonatype Guide PAT 格式验证、PostgreSQL 单组件测试及88个完整运行时依赖的多数据源漏洞检测。

完整多数据源扫描共获得485条漏洞记录及175个唯一 CVE。

与 NVD 基准扫描相比，OSSINDEX 补充了66个唯一 CVE，相对 CVE 数量增加60.55%。

OSS Index Analyzer 正常完成执行，多数据源检测核心功能验证通过。

实验同时发现 NVD 漏洞记录数量由124增加至418，但唯一 CVE 集合保持不变。该现象将作为后续漏洞去重实验的重点分析对象。

本阶段未修改 Dependency-Check 源码。

核心功能验收结论：PASS WITH WARNINGS。

CSV 归档数量、扫描退出码及凭证安全处理仍需最终确认。

# Step 7：漏洞匹配正确性验证

## 7.1 实验目的

验证 Dependency-Check 报告中的漏洞与实际 Maven 组件名称、组件版本及受影响范围是否正确匹配，分析 NVD 与 OSSINDEX 数据来源中可能存在的误报问题。

## 7.2 实验数据

- 完整多数据源扫描报告：485条漏洞记录。
- NVD 漏洞记录：418条。
- OSSINDEX 漏洞记录：67条。
- 项目级唯一 CVE：175个。
- 正向验证样本：12个。
- 负向验证样本：1个。

## 7.3 实验方法

1. 从 JSON 报告提取漏洞编号、数据来源、严重程度、PURL、CPE 和参考资料。
2. 结合 Maven 依赖树确认实际组件名称及版本。
3. 选择具有代表性的 NVD 和 OSSINDEX 漏洞。
4. 查询厂商安全公告及公开漏洞记录。
5. 对照受影响组件及版本范围。
6. 验证潜在误报及已修复版本的负向案例。
7. 统计测试结果并导出 CSV。

本次采用针对性抽样，而非随机抽样。

## 7.4 漏洞匹配验证结果

| ID | Component | Version | CVE | Source | Result |
|---|---|---|---|---|---|
| VM-01 | tomcat-embed-core | 10.1.24 | CVE-2024-50379 | NVD | TP |
| VM-02 | tomcat-embed-core | 10.1.24 | CVE-2024-52316 | NVD | TP |
| VM-03 | tomcat-embed-core | 10.1.24 | CVE-2024-56337 | NVD | TP |
| VM-04 | jackson-databind | 2.17.1 | CVE-2026-54512 | NVD | TP |
| VM-05 | log4j-api | 2.23.1 | CVE-2026-34479 | NVD | FP |
| VM-06 | postgresql | 42.7.3 | CVE-2026-42198 | NVD | TP |
| VM-07 | h2 | 2.2.224 | CVE-2018-14335 | OSSINDEX | FP |
| VM-08 | logback-core | 1.5.6 | CVE-2025-11226 | OSSINDEX | TP |
| VM-09 | spring-context | 6.1.8 | CVE-2025-22233 | OSSINDEX | TP |
| VM-10 | spring-core | 6.1.8 | CVE-2025-41249 | OSSINDEX | TP |
| VM-11 | spring-web | 6.1.8 | CVE-2024-38809 | OSSINDEX | TP |
| VM-12 | spring-webmvc | 6.1.8 | CVE-2024-38816 | OSSINDEX | TP |
| VM-13 | postgresql | 42.7.3 | CVE-2024-1597 | Combined | TN |

## 7.5 误报案例一：Log4j 组件匹配错误

### 实验现象

Dependency-Check 将 CVE-2026-34479 匹配至 log4j-api-2.23.1.jar。

### 证据

实际 PURL：

pkg:maven/org.apache.logging.log4j/log4j-api@2.23.1

实际 CPE：

cpe:2.3:a:apache:log4j:2.23.1:*:*:*:*:*:*:*

Maven 依赖树及报告关联记录中包含 log4j-api 和 log4j-to-slf4j，但未发现 log4j-1.2-api。

Apache 官方公告指定的受影响模块为 log4j-1.2-api。

### 实验结论

实际 Maven 模块与官方公告指定模块不一致，判定为组件级 False Positive。

CPE 产品级标识与 Maven 模块级标识存在粒度差异。具体内部匹配机制尚未通过源码分析确认。

参考：

https://logging.apache.org/security.html#CVE-2026-34479

## 7.6 误报案例二：H2 版本范围匹配错误

### 实验现象

OSSINDEX 将 CVE-2018-14335 匹配至 h2-2.2.224.jar。

### 证据

实际 PURL：

pkg:maven/com.h2database/h2@2.2.224

实际 CPE：

cpe:2.3:a:h2database:h2:2.2.224:*:*:*:*:*:*:*

H2 项目贡献者在 GitHub Issue #1294 中明确说明，从1.4.198 Beta开始，相关访问问题已经修复，该版本及后续版本不受此漏洞影响。

项目贡献者同时指出了 OSS Index 对该漏洞的错误报告问题。

### 实验结论

实际组件名称匹配，但当前版本不属于上述受影响版本，判定为版本范围 False Positive。

参考：

https://github.com/h2database/h2database/issues/1294

## 7.7 PostgreSQL 负向测试

| 指标 | 实际结果 |
|---|---|
| Component | PostgreSQL JDBC |
| ActualVersion | 42.7.3 |
| CVE | CVE-2024-1597 |
| FixedVersion | 42.7.2 |
| ExpectedDetection | False |
| ActualDetection | False |
| MatchedRecords | 0 |
| Result | True Negative |

参考：

https://jdbc.postgresql.org/changelogs/2024-02-21-42.7.2-release/

## 7.8 样本统计结果

| 指标 | 数量 |
|---|---:|
| True Positive | 10 |
| False Positive | 2 |
| True Negative | 1 |
| Total | 13 |

样本 Precision：

10 / 12 = 83.33%

样本 Accuracy：

11 / 13 = 84.62%

本次样本采用针对性选择，统计结果仅适用于所选测试案例，不能代表软件整体检测准确率。

未建立完整真实漏洞集合，因此不计算整体 Recall。

## 7.9 实验发现

本次实验发现两种不同类型的误报：

1. NVD 相关产品级标识与 Maven 模块级匹配粒度差异。
2. OSSINDEX 对已修复组件版本的错误漏洞关联。

两种漏洞来源均存在需要进一步核实的匹配结果。

此外，组件版本处于受影响范围内，不等同于漏洞在当前项目运行环境中可被实际利用。

## 7.10 实验产出

vulnerability-matching-validation.csv

该文件包含13个验证案例及其实际检测结果、预期检测结果、组件匹配状态、版本匹配状态、参考资料和最终结论。

## 7.11 功能验收

| ID | Test Item | Result | Status |
|---|---|---|---|
| VM-T01 | 漏洞记录提取 | 485条 | PASS |
| VM-T02 | 双数据源样本验证 | NVD及OSSINDEX | PASS |
| VM-T03 | 正向漏洞匹配验证 | 10个TP | PASS |
| VM-T04 | 组件级匹配正确性 | 发现Log4j误报 | PARTIAL |
| VM-T05 | 版本范围匹配正确性 | 发现H2误报 | PARTIAL |
| VM-T06 | 已修复版本负向验证 | PostgreSQL TN | PASS |
| VM-T07 | 样本统计 | Precision 83.33% | PASS |
| VM-T08 | CSV验证记录 | 预期13条 | 待确认 |

## 7.12 后续优化建议

- 引入 Maven ArtifactId 与 PURL 的模块级验证。
- 结合厂商安全公告核对受影响版本范围。
- 区分组件识别置信度与漏洞匹配置信度。
- 支持误报标记及人工复核功能。
- 保留原始漏洞数据及验证依据。
- 在展示漏洞时区分组件受影响状态与实际运行环境适用性。

## 7.13 实验结论

本阶段成功完成13个代表性漏洞匹配案例的验证。

其中10个为正确正向匹配，2个为误报，1个为正确负向检测。

实验发现 NVD 相关模块匹配粒度问题，以及 OSSINDEX 相关版本范围匹配问题。

漏洞匹配验证流程执行完成，但组件与版本匹配正确性存在局限，因此综合结论为 PARTIAL。

本次实验未修改 Dependency-Check 源码，也未删除或抑制原始误报记录。

# Step 8：漏洞去重验证（Vulnerability Deduplication）

## 8.1 实验目的

验证 Dependency-Check 多数据源扫描报告中重复漏洞的分布情况，建立项目级、组件级和数据来源级漏洞去重方法，并确保去重过程中保留漏洞与组件之间的对应关系。

同时分析启用 OSS Index 后，NVD 漏洞记录数量由124条增加至418条的原因。

## 8.2 实验数据来源

| 文件 | 用途 |
|---|---|
| dependency-check-report.json | NVD 基准扫描报告 |
| oss-index/dependency-check-report.json | 完整多数据源扫描报告 |
| dependency-tree-comparison.csv | Maven 组件身份及依赖路径 |
| vulnerability-source-comparison.csv | 漏洞来源对照 |
| vulnerability-matching-validation.csv | 人工漏洞匹配验证结果 |

本阶段直接复用已有实验数据，不进行新的漏洞扫描，不修改 Dependency-Check 源码。

## 8.3 实验基础数据

| 指标 | NVD 基准扫描 | NVD + OSSINDEX |
|---|---:|---:|
| Input JARs | 88 | 88 |
| Main Records | 120 | 133 |
| NVD Vulnerability Records | 124 | 418 |
| OSSINDEX Vulnerability Records | 0 | 67 |
| Total Vulnerability Records | 124 | 485 |
| NVD Unique CVEs | 109 | 109 |
| OSSINDEX Unique CVEs | 0 | 66 |
| Project Unique CVEs | 109 | 175 |

## 8.4 实验方法

1. 读取 NVD 基准报告和多数据源扫描报告。
2. 提取漏洞编号、组件名称、版本、PURL、CPE、漏洞来源及 Maven 引入路径。
3. 建立标准化组件身份标识。
4. 分别构建项目级、组件级及数据来源级去重键。
5. 使用 PowerShell Group-Object 对漏洞记录进行分组。
6. 对比不同去重层级的记录数量。
7. 分析启用 OSS Index 前后的 NVD 组件漏洞关系变化。
8. 检查代表性 CVE 的主要组件及关联组件变化。
9. 验证去重结果的数据完整性。
10. 导出结构化实验结果。

## 8.5 漏洞去重规则

### 8.5.1 项目级去重

唯一标识：

`CVE`

相同 CVE 在项目级统计中仅计为一个漏洞，同时保留对应的组件列表及漏洞来源。

适用于项目漏洞概览及风险统计。

### 8.5.2 组件级去重

唯一标识：

`GroupId + ArtifactId + Version + CVE`

如果无法取得 Maven GAV，则使用 SHA256 或文件路径作为备用组件身份。

不同组件关联同一 CVE 时，应保留各自的组件漏洞关系。

适用于组件漏洞定位及修复分析。

### 8.5.3 数据来源级去重

唯一标识：

`ComponentKey + CVE + Source`

用于识别同一个组件、同一个漏洞及同一个数据来源下的重复记录。

适用于漏洞来源追溯及数据一致性检查。

上述规则以 Dependency-Check 主要报告记录为基础，不自动将主记录漏洞分配给全部 Related Dependencies。

## 8.6 漏洞去重实验结果

| 去重层级 | 去重前 | 去重后 | 减少数量 |
|---|---:|---:|---:|
| Source-level | 485 | 485 | 0 |
| Component-level | 485 | 485 | 0 |
| Project-level | 485 | 175 | 310 |

### 项目级记录压缩比例

(485 - 175) / 485 × 100% = 63.92%

### 实验发现

- 项目级唯一 CVE 共175个。
- 组件级唯一漏洞关系共485条。
- 数据来源级唯一记录共485条。
- 未发现相同组件与 CVE 的重复关系。
- 未发现相同组件、CVE 与 Source 的重复关系。

项目级去重减少的310条记录属于相同 CVE 在不同组件标识中的额外出现次数，不能直接认定为无效漏洞记录。

## 8.7 跨数据源漏洞重复分析

| 指标 | 数量 |
|---|---:|
| NVD Unique CVEs | 109 |
| OSSINDEX Unique CVEs | 66 |
| Common CVEs | 0 |
| Combined Unique CVEs | 175 |

最终多数据源 JSON 报告中，NVD 与 OSSINDEX 的 CVE 集合不存在交集。

该结果仅说明最终报告中不存在相同 CVE 的跨来源重复输出，不能证明两个原始漏洞数据库不存在共同漏洞，也不能独立证明 Dependency-Check 内部跨数据源去重算法的正确性。

## 8.8 NVD 漏洞记录增长分析

### 8.8.1 组件漏洞关系变化

| 指标 | 数量 |
|---|---:|
| Baseline NVD Component-CVE Pairs | 124 |
| Combined NVD Component-CVE Pairs | 418 |
| New NVD Pairs | 294 |
| Removed NVD Pairs | 0 |

启用 OSS Index 后，原有124条 NVD 组件漏洞关系全部保留，并新增294条组件漏洞关系。

两次扫描报告中的109个唯一 NVD CVE 集合完全一致。

因此，NVD 漏洞记录数量增长并不代表新增了不同的 NVD CVE。

### 8.8.2 新增记录组件分布

| Component | Version | New NVD Pairs |
|---|---|---:|
| tomcat-embed-websocket | 10.1.24 | 56 |
| spring-tx | 6.1.8 | 35 |
| spring-expression | 6.1.8 | 35 |
| spring-web | 6.1.8 | 35 |
| spring-beans | 6.1.8 | 35 |
| spring-webmvc | 6.1.8 | 35 |
| spring-context | 6.1.8 | 35 |
| spring-boot-actuator-autoconfigure | 3.3.0 | 7 |
| spring-boot-actuator | 3.3.0 | 7 |
| spring-boot-starter | 3.3.0 | 7 |
| spring-boot-autoconfigure | 3.3.0 | 7 |
| Total | | 294 |

### 8.8.3 产品家族分布

| Product Family | Components | New Records | Percentage |
|---|---:|---:|---:|
| Spring Framework | 6 | 210 | 71.43% |
| Apache Tomcat | 1 | 56 | 19.05% |
| Spring Boot | 4 | 28 | 9.52% |
| Total | 11 | 294 | 100% |

新增漏洞关系主要集中于 Spring Framework、Spring Boot 和 Apache Tomcat 产品家族。

新增数量与 NVD 基准报告中对应产品主要组件的漏洞记录数量具有明显对应关系。

294 = 6 × 35 + 56 + 4 × 7

该现象支持组件归并结构变化及产品级漏洞关联扩展的解释，但尚未通过源码分析确认全部内部处理机制。

## 8.9 代表性漏洞案例：CVE-2026-22745

### 8.9.1 启用 OSS Index 前

主要组件：

`spring-core-6.1.8.jar`

关联组件：

- spring-aop
- spring-aspects
- spring-beans
- spring-context
- spring-context-support
- spring-expression
- spring-jcl
- spring-jdbc
- spring-orm
- spring-tx
- spring-web
- spring-webmvc

该 CVE 仅出现在 spring-core 的主要漏洞记录中。

主要记录数量为1，关联组件数量为12。

### 8.9.2 启用 OSS Index 后

该 CVE 分别出现在以下7个主要组件记录中：

| Main Component | Version | CVE Records |
|---|---|---:|
| spring-beans | 6.1.8 | 1 |
| spring-context | 6.1.8 | 1 |
| spring-core | 6.1.8 | 1 |
| spring-expression | 6.1.8 | 1 |
| spring-tx | 6.1.8 | 1 |
| spring-web | 6.1.8 | 1 |
| spring-webmvc | 6.1.8 | 1 |

其中 spring-tx 主要记录包含以下6个关联组件：

- spring-aop
- spring-aspects
- spring-context-support
- spring-jcl
- spring-jdbc
- spring-orm

### 8.9.3 CPE 对照

上述组件使用相同的 Spring Framework 产品级 CPE：

`cpe:2.3:a:pivotal_software:spring_framework:6.1.8:*:*:*:*:*:*:*`

`cpe:2.3:a:springsource:spring_framework:6.1.8:*:*:*:*:*:*:*`

`cpe:2.3:a:vmware:spring_framework:6.1.8:*:*:*:*:*:*:*`

### 8.9.4 实验结果

| 指标 | Before OSSINDEX | After OSSINDEX |
|---|---:|---:|
| 涉及组件数量 | 13 | 13 |
| Main Records | 1 | 7 |
| Related Records | 12 | 6 |
| CVE Records | 1 | 7 |
| Unique CVEs | 1 | 1 |

实验确认两次扫描报告的组件归并结构发生变化。

原本属于 Related Dependencies 的部分组件成为独立主要记录，使同一个产品级 CVE 出现在多个组件记录中。

该案例能够解释部分 NVD 漏洞记录增长现象。

但是否所有被关联模块均实际受到该漏洞影响，仍需通过模块级漏洞匹配进一步确认。

## 8.10 去重数据完整性验证

完整性验证包括：

- 原始记录总数核对。
- 项目级分组记录数量核对。
- 组件级分组记录数量核对。
- 数据来源级分组记录数量核对。
- 去重前后组件-CVE 集合一致性检查。

| 检查项目 | 预期结果 | 状态 |
|---|---|---|
| Original Records | 485 | 已确认 |
| Project Grouped Records | 485 | 待最终核对 |
| Component Grouped Records | 485 | 待最终核对 |
| Source Grouped Records | 485 | 待最终核对 |
| Project Integrity | True | 待最终核对 |
| Component Integrity | True | 待最终核对 |
| Source Integrity | True | 待最终核对 |
| Component-CVE Set Difference | 无差异 | 待最终核对 |

去重过程不覆盖、不删除原始 Dependency-Check 报告。

## 8.11 实验产出

| 文件 | 预期记录数量 | 用途 |
|---|---:|---|
| project-unique-vulnerabilities.csv | 175 | 项目级唯一漏洞及关联组件 |
| component-unique-vulnerabilities.csv | 485 | 组件级唯一漏洞关系 |
| vulnerability-deduplication-summary.csv | 12 | 整体去重统计及 NVD 差异 |

CSV 文件存在性和最终记录数量需在归档前确认。

## 8.12 功能测试验收

| ID | Test Item | Actual Result | Status |
|---|---|---|---|
| DEDUP-01 | 原始漏洞记录提取 | 485条 | PASS |
| DEDUP-02 | 项目级去重 | 175个唯一 CVE | PASS |
| DEDUP-03 | 组件级去重 | 485个唯一组件漏洞关系 | PASS |
| DEDUP-04 | 数据来源级去重 | 485条唯一记录 | PASS |
| DEDUP-05 | 相同组件重复漏洞检查 | 0条 | PASS |
| DEDUP-06 | 最终报告跨源 CVE 重叠检查 | 0个 | PASS |
| DEDUP-07 | NVD 组件漏洞关系对照 | 新增294条，消失0条 | PASS |
| DEDUP-08 | 代表性漏洞归并分析 | Main Records由1增加至7 | PASS |
| DEDUP-09 | 去重完整性检查 | 待最终核对 | PENDING |
| DEDUP-10 | CSV 文件导出 | 待确认 | PENDING |
| DEDUP-11 | 内部跨来源去重算法验证 | 缺少合并前数据 | NOT VERIFIED |

## 8.13 实验限制

1. 本次去重验证基于 Dependency-Check 最终 JSON 报告，不涉及内部漏洞去重算法修改。
2. 组件身份主要使用 Maven GAV，必要时使用 SHA256 或文件路径作为备用标识。
3. 项目级唯一漏洞数量不等同于实际受影响组件数量。
4. 相同 CVE 出现在多个组件中，不代表这些组件均已确认受到该漏洞影响。
5. 未取得 NVD 与 OSSINDEX 合并前的完整独立数据，因此不能验证内部跨来源去重算法的全部行为。
6. 组件归并结构变化的具体源码实现及触发机制尚未确认。
7. Step 7 中发现的误报记录仍保留在原始报告及去重统计中，误报过滤与漏洞去重属于不同处理环节。

## 8.14 后续开发建议

后续本地端及 Web 端封装应分别提供：

- 项目级唯一漏洞统计。
- 组件级漏洞详情查询。
- 数据来源追溯。
- Maven 依赖引入路径查询。
- 关联组件展示。
- 人工误报标记。
- 原始漏洞报告查看。
- 去重前后数据完整性检查。

建议建立漏洞实体、组件实体以及组件漏洞关联关系，避免仅使用 CVE 作为唯一存储键而丢失不同组件的漏洞关联信息。

## 8.15 实验结论

本阶段成功完成项目级、组件级及数据来源级漏洞去重对照。

完整多数据源报告共包含485条漏洞记录及175个唯一 CVE。

在本次组件身份规则下，未发现相同组件与 CVE 的重复关系，也未发现相同组件、CVE 与数据来源的重复关系。

启用 OSS Index 后，NVD 漏洞记录由124条增加至418条，新增294条组件漏洞关系，但唯一 NVD CVE 集合保持不变。

通过 CVE-2026-22745 代表性案例，确认启用 OSS Index 前后的报告组件归并结构存在变化。该变化能够解释部分漏洞记录数量增长现象。

项目级统计应对 CVE 进行去重，同时保留组件级漏洞关联及数据来源信息。

本阶段核心报告数据去重验证通过，完整性检查及 CSV 归档待最终确认。

Dependency-Check 内部跨数据源去重算法的完整正确性尚未得到独立验证。

### 最终 CSV 数据验收

对实验产生的14份核心CSV文件进行记录数量一致性验证。

| Metric | Result |
|---|---:|
| Expected Files | 14 |
| Checked Files | 14 |
| Passed Files | 14 |
| Failed Files | 0 |
| Acceptance Rate | 100% |

全部CSV文件的实际记录数量与预期实验结果一致。

CSV文件数量验收结论：PASS。

### 最终实验结论

Spring PetClinic核心实验流程已完成。

本次实验成功验证Dependency-Check的基础运行、依赖识别、依赖树对照、扫描范围对照、OSS Index多数据源检测、漏洞匹配及报告级漏洞去重功能。

实验过程中未修改Dependency-Check核心源码。

实验发现的组件识别局限、漏洞误报及组件归并问题已记录，作为后续软件封装及功能优化的参考依据。

- 核心实验执行：COMPLETED
- CSV数据验收：PASS
- 基础功能验收：PASS WITH LIMITATIONS
- 漏洞匹配正确性：PARTIAL
- 内部跨来源去重算法：NOT VERIFIED
- 最终归档及敏感信息检查：PENDING

本实验不再增加新的扫描测试。