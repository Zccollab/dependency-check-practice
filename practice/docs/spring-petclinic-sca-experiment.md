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

## 3. 实验流程总览

```mermaid
flowchart TD
    A[获取官方开源项目] --> B[固定 Git Commit]
    B --> C[阅读 POM 和解析 Maven 依赖树]
    C --> D[区分直接依赖和传递依赖]
    D --> E[确定已知漏洞验证目标]
    E --> F[复制全部运行依赖 JAR]
    F --> G[Dependency-Check CLI 批量扫描]
    G --> H[JSON 和 HTML 报告]
    H --> I[统计漏洞与验证输入文件覆盖]
    I --> J[核对 CVE 与分析日志]
    J --> K[记录结论和待验证事项]
```

Maven 负责解析依赖关系和收集文件，Dependency-Check CLI 负责分析实际文件、识别组件并匹配漏洞。这里没有使用 Dependency-Check Maven Plugin，也没有启动 PetClinic 应用。

## 4. 创建实验目录并下载项目

**目的：** 建立独立实验环境，避免修改 Dependency-Check 自身源码仓库。

以下命令用于从零复现；已经下载项目时不要重复 clone。

```powershell
$exp = 'D:\实习\sca-experiments\experiment-03'
New-Item -ItemType Directory -Force "$exp\reports" | Out-Null
Set-Location $exp
git clone https://github.com/spring-projects/spring-petclinic.git
Set-Location "$exp\spring-petclinic"
Get-ChildItem -Force
```

- `New-Item` 创建报告目录及不存在的父目录。
- `git clone` 自动创建项目源码目录。
- `Get-ChildItem -Force` 查看普通文件及隐藏文件，确认 `pom.xml`、`mvnw.cmd`、`.mvn` 和 `src`。

**实际结果：** 项目已下载成功，实际路径为 `D:\实习\sca-experiments\experiment-03\spring-petclinic`。

## 5. 固定项目历史版本

**目的：** 使实验可复现，避免默认分支后续更新导致依赖版本改变，并选择可能存在明确已知漏洞的历史依赖。

本次实际执行过的命令：

```powershell
git tag --sort=-creatordate
git log --before="2024-07-01" -10 --oneline
$commit = git rev-list -1 --before="2024-07-01" HEAD
git checkout --detach $commit
git log -1 --format="%H %ad %s" --date=iso
git log -1 --format="%H %ad %s" --date=iso |
    Out-File ..\reports\project-version.txt -Encoding UTF8
```

复现实验时，直接使用已知完整 Commit 更可靠：

```powershell
git checkout --detach d8fcd11e677102a795326ef73df09b50a646f849
```

`git log` 用于查看历史；`rev-list` 用于选择历史提交；`checkout --detach` 固定工作树到具体提交，不创建或修改分支。历史截止日期是实验设计选择，并非官方规定。

**实际输出：**

```text
HEAD is now at d8fcd11 Upgrade to Maven 3.9.7
d8fcd11e677102a795326ef73df09b50a646f849 2024-05-26 20:16:44 +0200 Upgrade to Maven 3.9.7
```

## 6. 阅读 pom.xml 与检查 Maven 环境

**目的：** 理解项目的构建配置和依赖声明，并确保 Maven 可运行。

```powershell
code pom.xml
Get-Content pom.xml -TotalCount 100
Get-Content .\.mvn\wrapper\maven-wrapper.properties
java -version
.\mvnw.cmd -version
```

| POM 元素 | 作用 |
| --- | --- |
| `parent` | 继承父项目配置，例如 Spring Boot 的依赖管理 |
| `groupId` / `artifactId` / `version` | Maven 项目坐标 |
| `properties` | Java 版本及其他配置属性 |
| `dependencies` | 声明依赖 |
| `dependencyManagement` | 管理依赖版本，并不自动引入所有声明的组件 |
| `build` / `plugins` | 构建过程及插件配置 |

Maven Wrapper 使用项目指定的 Maven 发行版，不要求全局安装相同版本 Maven。运行第三方项目的 Wrapper 和 Maven 插件前应检查来源与配置；本实验不需要执行应用、安装数据库或编译业务代码。

**实际结果：** POM 已打开，后续依赖树已成功获得；Java/Maven 版本命令的实际输出尚未提供。

## 7. 生成并保存 Maven 依赖树

**目的：** 获取实际解析出的组件版本、scope 和层级，而不是只看 POM 中声明的名称。

在 PetClinic 目录运行：

```powershell
.\mvnw.cmd dependency:tree "-Dscope=runtime" "-DoutputFile=../reports/dependency-tree.txt"
Get-Content ..\reports\dependency-tree.txt
```

补充保存有效 POM（推荐，实际生成情况待确认）：

```powershell
.\mvnw.cmd help:effective-pom "-Doutput=../reports/effective-pom.xml"
```

`dependency:tree` 展示解析后的依赖关系；`scope=runtime` 对应运行所需的 compile 和 runtime 依赖。Effective POM 展示继承和属性解析后的配置。

### 7.1 如何阅读依赖树

本次实际依赖树节选：

```text
org.springframework.samples:spring-petclinic:jar:3.3.0-SNAPSHOT
+- org.springframework.boot:spring-boot-starter-web:jar:3.3.0:compile
|  +- org.springframework.boot:spring-boot-starter-tomcat:jar:3.3.0:compile
|  |  +- org.apache.tomcat.embed:tomcat-embed-core:jar:10.1.24:compile
|  |  \- org.apache.tomcat.embed:tomcat-embed-websocket:jar:10.1.24:compile
|  +- org.springframework:spring-web:jar:6.1.8:compile
|  \- org.springframework:spring-webmvc:jar:6.1.8:compile
|     \- org.springframework:spring-expression:jar:6.1.8:compile
```

无缩进的 `+-` 或 `\-` 是根项目的直接依赖；缩进一层或更多是传递依赖。`\-` 只表示同层最后一个节点，不表示依赖类型。

坐标格式一般为 `groupId:artifactId:type:version:scope`。例如 `org.apache.tomcat.embed:tomcat-embed-core:jar:10.1.24:compile`。

### 7.2 直接依赖列表（实际依赖树）

| Artifact ID | Version |
| --- | --- |
| spring-boot-starter-actuator | 3.3.0 |
| spring-boot-starter-cache | 3.3.0 |
| spring-boot-starter-data-jpa | 3.3.0 |
| spring-boot-starter-web | 3.3.0 |
| spring-boot-starter-validation | 3.3.0 |
| spring-boot-starter-thymeleaf | 3.3.0 |
| h2 | 2.2.224 |
| mysql-connector-j | 8.3.0 |
| postgresql | 42.7.3 |
| cache-api | 1.1.1 |
| caffeine | 3.1.8 |
| bootstrap | 5.3.3 |
| font-awesome | 4.7.0 |
| jakarta.xml.bind-api | 4.0.2 |

### 7.3 自动统计依赖树

```powershell
$tree = Get-Content ..\reports\dependency-tree.txt
$direct = @($tree | Select-String '^(\+-|\\-)').Count
$total = @($tree | Select-String '(\+-|\\-)').Count
$transitive = $total - $direct
"Direct dependencies: $direct"
"Transitive dependencies: $transitive"
"Total dependency tree entries: $total"
```

这里统计的是树中显示的条目，不是报告记录或 JAR 文件数量。当前已确认14个直接依赖。此前提供的依赖树文本与88个实际输入 JAR 并非已经证明一一对应，因此不直接使用 `88 - 14` 作为已验证的传递依赖数量。

## 8. 建立预期漏洞验证目标

**目的：** 在扫描前建立独立的已知漏洞预期，避免将工具自身输出当成正确性的唯一依据。

从实际依赖树选取 Tomcat：

```powershell
Get-Content ..\reports\dependency-tree.txt |
    Select-String 'tomcat-embed-core|spring-web|jackson|postgresql'
```

| 项目 | 内容 |
| --- | --- |
| Maven 坐标 | org.apache.tomcat.embed:tomcat-embed-core |
| 实际版本 | 10.1.24 |
| 依赖类型 | 传递依赖 |
| 目标漏洞 | CVE-2024-50379 |
| Tomcat 10.1.x 受影响范围 | 10.1.0-M1 至 10.1.33 |
| 修复版本 | 10.1.34 |

核对来源：[Apache Tomcat 官方安全公告](https://tomcat.apache.org/security-10.html)、[NVD CVE-2024-50379](https://nvd.nist.gov/vuln/detail/CVE-2024-50379)。NVD 的完整 CPE 配置应保存证据截图或记录，当前未提供该项实际截图。

预期：在全部依赖扫描中，目标 CVE 应出现在 Tomcat 对应报告记录中。此目标只是阳性验证用例，并非限制扫描范围。组件版本受影响不等于 PetClinic 满足漏洞利用条件。

## 9. 收集项目全部运行依赖 JAR

**目的：** 将 Maven 已解析的第三方依赖转换成 CLI 能直接读取的实际文件集合。

在 PetClinic 目录运行：

```powershell
.\mvnw.cmd dependency:copy-dependencies `
    "-DincludeScope=runtime" `
    "-DexcludeTransitive=false" `
    "-DoutputDirectory=target/all-dependencies"
```

| 参数 | 作用 |
| --- | --- |
| dependency:copy-dependencies | 解析并复制依赖文件 |
| includeScope=runtime | 包含 compile 与 runtime 依赖 |
| excludeTransitive=false | 包含传递依赖 |
| outputDirectory | 指定输出目录，Maven 自动创建 |

检查文件数量和目标 JAR：

```powershell
$jars = @(Get-ChildItem .\target\all-dependencies -File -Filter *.jar)
$jars.Count
Get-Item .\target\all-dependencies\tomcat-embed-core-10.1.24.jar
$jars | Select-Object Name, Length |
    Export-Csv ..\reports\dependency-files.csv -NoTypeInformation -Encoding UTF8
```

**实际结果：** 输入目录包含88个 JAR。CSV 是否已保存尚未提供证据。

注意：复现时使用新的空输出目录，避免旧 JAR 残留影响统计；无需运行 `mvn package` 或启动业务服务。若要验证依赖收集是否完整，还应将 Maven 解析清单与实际 JAR 逐项对照，而不仅比较数量。

## 10. 执行 Dependency-Check CLI 批量扫描

**目的：** 验证工具对真实项目多个运行依赖的组件识别、漏洞匹配和报告生成能力。

```powershell
Set-Location 'D:\实习\DependencyCheck'
.\cli\target\release\bin\dependency-check.bat `
    --project "Spring PetClinic Full Runtime Dependencies" `
    --scan "D:\实习\sca-experiments\experiment-03\spring-petclinic\target\all-dependencies" `
    --data "D:\实习\dependency-check-data" `
    --noupdate `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "D:\实习\sca-experiments\experiment-03\reports" `
    --log "D:\实习\sca-experiments\experiment-03\reports\scan.log"
```

扫描结束后立即记录原生程序退出码（本次未提供，后续复现时执行）：

```powershell
$scanExitCode = $LASTEXITCODE
"Scan exit code: $scanExitCode"
```

| 参数 | 功能 |
| --- | --- |
| --project | 设置报告项目名称 |
| --scan | 扫描整个依赖目录，而非单个 JAR |
| --data | 复用前期初始化的本地数据库目录 |
| --noupdate | 禁止自动更新漏洞等数据，不代表完全离线 |
| --format HTML / JSON | 同时生成供人阅读和程序解析的报告 |
| --prettyPrint | 格式化结构化报告 |
| --out | 报告输出目录 |
| --log | 运行日志路径 |

**实际结果：** JSON 报告已成功生成并可读取，已检出漏洞。HTML 文件打开情况、退出码、扫描总耗时待记录。

### 10.1 扫描耗时较长时如何排查

在另一个 PowerShell 窗口查看日志，不必先中断扫描：

```powershell
Get-Content 'D:\实习\sca-experiments\experiment-03\reports\scan.log' -Tail 30 -Wait
```

`-Wait` 持续显示新增日志；在日志查看窗口按 Ctrl+C 只停止日志查看。Central Analyzer 等分析器可能访问外部服务，但本次耗时原因尚未通过日志确认，不能直接归因于网络或某一分析器。不要为了加速擅自关闭分析器，否则会改变实验配置并可能影响匹配结果。

## 11. 读取 JSON 并统计扫描结果

**目的：** 将扫描报告转化为可复核的数据，区分依赖记录、漏洞记录与去重 CVE。

```powershell
$exp = 'D:\实习\sca-experiments\experiment-03'
$report = Get-Content "$exp\reports\dependency-check-report.json" -Encoding UTF8 -Raw |
    ConvertFrom-Json

$dependencies = @($report.dependencies)
$vulnerable = @($dependencies | Where-Object { $_.vulnerabilities })
$vulnerabilities = @($dependencies.vulnerabilities | Where-Object { $_ })

"Total dependencies: $($dependencies.Count)"
"Vulnerable dependencies: $($vulnerable.Count)"
"Vulnerability records: $($vulnerabilities.Count)"
"Unique CVEs: $(@($vulnerabilities.name | Where-Object { $_ -match '^CVE-' } | Sort-Object -Unique).Count)"

$report.dependencies.vulnerabilities |
    Group-Object severity | Select-Object Name, Count
```

`Get-Content -Encoding UTF8 -Raw` 将 JSON 作为完整 UTF-8 文本读取，避免中文路径乱码；`ConvertFrom-Json` 将文本转换为可查询对象。

### 11.1 实际结果

| 指标 | 实际值 |
| --- | ---: |
| 输入 JAR | 88 |
| 报告主要依赖记录 | 120 |
| 存在漏洞的依赖记录 | 10 |
| 漏洞记录总数 | 124 |
| 去重 CVE | 109 |
| CRITICAL | 29 |
| HIGH | 51 |
| MEDIUM | 39 |
| LOW | 5 |

严重程度计数合计为124，与漏洞记录总数一致。HIGH + CRITICAL 为80条，占64.5%。这里统计的是报告记录，不是经过人工确认的独立可利用漏洞数量。

### 11.2 查看每个组件及对应漏洞

```powershell
$report.dependencies | Where-Object { $_.vulnerabilities } |
    Select-Object fileName, @{
        Name='CVEs'; Expression={ $_.vulnerabilities.name -join ', ' }
    } | Format-List
```

| 报告组件 | 漏洞记录数 |
| --- | ---: |
| jackson-databind-2.17.1.jar | 4 |
| log4j-api-2.23.1.jar | 3 |
| postgresql-42.7.3.jar | 1 |
| spring-boot-3.3.0.jar | 7 |
| spring-boot-starter-data-jpa-3.3.0.jar | 8 |
| spring-boot-starter-thymeleaf-3.3.0.jar | 7 |
| spring-core-6.1.8.jar | 35 |
| spring-data-jpa-3.3.0.jar | 1 |
| thymeleaf-3.1.2.RELEASE.jar | 2 |
| tomcat-embed-core-10.1.24.jar | 56 |
| **合计** | **124** |

建议导出逐条漏洞记录，便于后续核对（补充操作）：

```powershell
$rows = foreach ($dep in $report.dependencies) {
    foreach ($vuln in $dep.vulnerabilities) {
        [PSCustomObject]@{
            Component = $dep.fileName
            CVE = $vuln.name
            Severity = $vuln.severity
            Source = $vuln.source
        }
    }
}
$rows | Export-Csv "$exp\reports\vulnerability-records.csv" -NoTypeInformation -Encoding UTF8
```

## 12. 验证输入文件记录覆盖率

**目的：** 确认每个实际输入 JAR 都在报告中得到体现，避免仅凭报告条目数量推断扫描完整性。

### 12.1 初次对比（实际执行）

```powershell
$jars = @(Get-ChildItem "$exp\spring-petclinic\target\all-dependencies" -Filter *.jar -File)
"Input JARs: $($jars.Count)"
"Reported dependencies: $($report.dependencies.Count)"
Compare-Object `
    -ReferenceObject @($jars.Name | Sort-Object -Unique) `
    -DifferenceObject @($report.dependencies.fileName | Sort-Object -Unique)
```

`<=` 表示输入中有但报告主要记录中没有同名条目；`=>` 表示报告中存在额外名称。初次比较发现 Spring、Jackson 等若干 JAR 未作为主要记录出现，另有 Bootstrap、Font Awesome、H2 的内部资源记录，例如：

```text
bootstrap-5.3.3.jar: bootstrap.bundle.js    =>
bootstrap-5.3.3.jar: package.json           =>
h2-2.2.224.jar: data.zip: table.js          =>
spring-web-6.1.8.jar                       <=
logback-classic-1.5.6.jar                   <=
```

不能直接把 `<=` 当作漏扫。报告可能记录归档内部资源，也可能将关联组件放在 `relatedDependencies` 中。

### 12.2 检查关联依赖

```powershell
$report.dependencies | Where-Object { $_.relatedDependencies } |
    ForEach-Object {
        "Main Dependency: $($_.fileName)"
        $_.relatedDependencies | Select-Object fileName, filePath
    }
```

这一步查看主要依赖与关联文件之间的关系。具体合并规则及执行分析器需要结合日志和源码进一步确认。

### 12.3 合并主要记录与关联记录（实际执行）

```powershell
$mainFiles = @($report.dependencies.fileName)
$relatedFiles = @(
    $report.dependencies.relatedDependencies |
        Where-Object { $_ } |
        ForEach-Object { $_.fileName }
)
$allReportedFiles = @(
    ($mainFiles + $relatedFiles) |
        Where-Object { $_ } | Sort-Object -Unique
)
$missing = @($jars.Name | Where-Object { $_ -notin $allReportedFiles })
"Input JARs: $($jars.Count)"
"Covered JARs: $($jars.Count - $missing.Count)"
"Missing JARs: $($missing.Count)"
"Coverage: $([math]::Round(($jars.Count - $missing.Count) / $jars.Count * 100, 2))%"
$missing
```

**实际输出：**

```text
Input JARs: 88
Covered JARs: 88
Missing JARs: 0
Coverage: 100%
```

覆盖率公式：报告主要记录或关联记录中出现的输入 JAR 名称数量 / 输入 JAR 数量 × 100%。

**结论：** 本次88个输入 JAR 均有对应的报告名称记录。88与120不相等，至少部分原因是归档内部文件记录和关联依赖归类。该指标是按文件名计算的记录覆盖率，不是哈希级身份验证、漏洞检测准确率或整个 Maven 依赖解析完整率。

## 13. 验证组件识别与 CVE 匹配正确性

**目的：** 确认报告中的组件身份、版本和漏洞影响范围是否匹配，而不是只判断有没有漏洞输出。

### 13.1 查看 CPE、PURL 及漏洞数量

```powershell
$report.dependencies | Select-Object fileName, @{
    Name='CPE'; Expression={ $_.vulnerabilityIds.id -join ', ' }
}, @{
    Name='PURL'; Expression={ $_.packages.id -join ', ' }
}, @{
    Name='VulnerabilityCount'; Expression={ @($_.vulnerabilities | Where-Object { $_ }).Count }
} | Format-Table -AutoSize
```

CPE 是软件产品标识，用于关联 NVD 等漏洞数据；PURL 是软件包标识，可表达 Maven groupId、artifactId 和版本。没有 CPE 或 PURL 不自动等于漏扫，应结合组件类型、证据和分析器情况判断。

### 13.2 验证预先选定的目标 CVE

```powershell
$tomcat = $report.dependencies | Where-Object {
    $_.fileName -eq 'tomcat-embed-core-10.1.24.jar'
}
$tomcat.vulnerabilityIds | Select-Object id, confidence
$tomcat.packages | Select-Object id, confidence
$tomcat.vulnerabilities | Where-Object {
    $_.name -eq 'CVE-2024-50379'
} | Select-Object name, severity, source
```

**已观察结果：** 用户提供的实际报告漏洞列表中，`tomcat-embed-core-10.1.24.jar` 包含 `CVE-2024-50379`；与预先选定的组件及受影响版本一致。实际 CPE、PURL、漏洞来源与评分字段仍需保存输出证据。

### 13.3 其他组件的抽样验证

以下是根据实际报告选定的核对候选项，不将未经保存原始证据的外部查询结果直接写为验收通过。

| 组件及版本 | 报告 CVE | 核对来源 | 状态 |
| --- | --- | --- | --- |
| Tomcat 10.1.24 | CVE-2024-50379 | Apache / NVD | 预期目标已检出，产品版本符合已知公告 |
| Tomcat 10.1.24 | CVE-2025-24813 | Apache / NVD | 待保存核对证据 |
| Jackson Databind 2.17.1 | CVE-2026-54512 | GitHub Advisory / NVD | 待核对组件及版本 |
| PostgreSQL 42.7.3 | CVE-2026-42198 | 官方公告 / NVD | 待核对组件及版本 |
| Spring Data JPA 3.3.0 | CVE-2026-47834 | Spring 官方公告 / NVD | 待核对组件及版本 |
| Spring Core 6.1.8 | CVE-2024-38820 | Spring 官方公告 / NVD | 待核对具体关联模块 |

核对顺序：Maven 坐标与版本 → 官方公告受影响组件与版本范围 → NVD CPE 配置 → 报告实际标识和漏洞来源 → 记录通过、未通过或证据不足。若漏洞需要特定配置，应注明条件，不声称应用必然可利用。

抽查已报告漏洞可评价抽样匹配正确性；不能据此计算全部124条记录的精确率，也不能在缺少完整真实漏洞基准的情况下计算召回率。

### 13.4 检查重复 CVE 与关联模块

```powershell
$report.dependencies | Where-Object { $_.fileName -like 'spring-boot*' } |
    Select-Object fileName, @{
        Name='CPE'; Expression={ $_.vulnerabilityIds.id -join ', ' }
    }, @{
        Name='PURL'; Expression={ $_.packages.id -join ', ' }
    } | Format-List

$spring = $report.dependencies | Where-Object { $_.fileName -eq 'spring-core-6.1.8.jar' }
$spring.relatedDependencies | Select-Object fileName
```

实际报告存在多个 Spring Boot 记录关联相同 CVE 的现象。可能与产品级 CPE 或依赖归类有关，尚未获得上述命令输出，不能确定具体原因或判定为误报。

## 14. 检查 HTML 报告生成与展示功能

**目的：** 验证报告不仅可由程序读取，也能供开发人员直接浏览和核查。

由于扫描时已指定 `--format HTML`，通常无需再次扫描。

```powershell
Get-Item "$exp\reports\dependency-check-report.html" |
    Select-Object Name, Length, LastWriteTime
Invoke-Item "$exp\reports\dependency-check-report.html"
```

检查文件存在、大小和修改时间，确认是本次生成的报告；使用默认浏览器打开。核对项目名称、扫描信息、组件列表、关联依赖、CPE/PURL、漏洞详情和目标 CVE，并与 JSON 相同统计口径下的数据比较。

**当前状态：** 已提供检查命令，但尚未收到 HTML 文件存在和正常打开的实际证据，因此此项暂不标记通过。

## 15. 日志分析与异常验证

**目的：** 确定分析器是否运行、是否存在警告和错误，并分析扫描耗时较长的原因。

```powershell
Get-Content "$exp\reports\scan.log" -Tail 30
Select-String -Path "$exp\reports\scan.log" -Pattern 'Finished.*Analyzer|Analysis Complete'
Select-String -Path "$exp\reports\scan.log" -Pattern '\bERROR\b|\bWARN\b'
Select-String -Path "$exp\reports\scan.log" -Pattern 'Bundling|Merging|related dependency'
```

可选源码阅读（本地文件存在时）：

```powershell
code 'D:\实习\DependencyCheck\core\src\main\java\org\owasp\dependencycheck\analyzer\DependencyBundlingAnalyzer.java'
```

通过日志和源码验证依赖归类机制，而非仅根据报告推断。注意警告不一定意味着扫描失败，但必须记录对功能测试结论的影响。当前尚未获得本次扫描日志的具体耗时与异常输出。

## 16. 功能验证矩阵

| ID | 验证内容 | 实际结果 / 证据 | 状态 |
| --- | --- | --- | --- |
| TC-01 | 固定官方测试工程版本 | Git Commit 已记录 | 通过 |
| TC-02 | Maven 依赖解析 | 已获取运行依赖树，14个直接依赖 | 通过 |
| TC-03 | 依赖文件收集 | 实际目录88个 JAR；与树完整逐项核对待做 | 部分验证 |
| TC-04 | 批量扫描 | 已生成120条主要依赖记录 | 通过 |
| TC-05 | 输入文件记录覆盖 | 88/88，缺失0 | 通过 |
| TC-06 | 归档内部资源识别 | 报告出现 Bootstrap、H2 等内部资源 | 已观察 |
| TC-07 | 关联依赖记录 | 合并 relatedDependencies 后覆盖率100% | 通过 |
| TC-08 | 预期 CVE 检测 | Tomcat 检出 CVE-2024-50379 | 通过（目标用例） |
| TC-09 | 组件标识与其他 CVE 核对 | 待保存标识及外部公告证据 | 待验证 |
| TC-10 | 严重程度统计 | 四类合计124，与记录数一致 | 通过 |
| TC-11 | JSON 报告生成与解析 | 已成功读取并统计 | 通过 |
| TC-12 | HTML 报告展示 | 待确认文件和浏览器展示 | 待验证 |
| TC-13 | 日志、异常、耗时 | 待检查实际日志 | 待验证 |
| TC-14 | 直接/传递依赖对照 | 尚未执行仅直接依赖扫描 | 待验证 |

## 17. 实验结论

本次实验已成功使用 Spring 官方 PetClinic 项目的固定历史提交，完成 Maven 运行依赖解析、88个 JAR 的批量扫描及 JSON 结果分析。报告包含120条主要依赖记录、10条存在漏洞的依赖记录、124条漏洞记录和109个去重 CVE。

通过主要记录与关联记录的合并核对，确认全部88个输入 JAR 均有对应名称记录，记录覆盖率为100%。同时观察到归档内部资源和关联依赖归类现象，解释了报告记录数不能直接等同于输入 JAR 数量。

预先设定的 Tomcat CVE-2024-50379 检测目标已达到。实验支持 Dependency-Check CLI 能够适配该真实 Maven 项目的运行依赖扫描流程，但不能证明全部漏洞匹配均正确，也不能代表所有分析器、报告功能和所有项目类型已经验收通过。

## 18. 后续实验（未执行）

复用同一 PetClinic 提交及数据库，收集仅直接依赖作为对照：

```powershell
Set-Location "$exp\spring-petclinic"
.\mvnw.cmd dependency:copy-dependencies `
    "-DincludeScope=runtime" `
    "-DexcludeTransitive=true" `
    "-DoutputDirectory=target/direct-dependencies"
```

创建单独报告目录，保持其他扫描配置不变：

```powershell
New-Item -ItemType Directory -Force "$exp\reports-direct" | Out-Null
Set-Location 'D:\实习\DependencyCheck'
.\cli\target\release\bin\dependency-check.bat `
    --project "Spring PetClinic Direct Dependencies" `
    --scan "$exp\spring-petclinic\target\direct-dependencies" `
    --data 'D:\实习\dependency-check-data' `
    --noupdate `
    --format HTML `
    --format JSON `
    --prettyPrint `
    --out "$exp\reports-direct" `
    --log "$exp\reports-direct\scan.log"
```

比较两组输入 JAR、报告记录及目标 CVE，尤其确认 Tomcat JAR 是否仅存在于全部依赖组。这个对照验证的是 Maven 解析传递依赖之后 CLI 对这些文件的检测能力，不是 CLI 自行构建 Maven 依赖树的能力。后续还可开展 Dependency-Check 自身多模块依赖扫描，具体范围以导师要求为准。

## 19. 目录与交付文件

```text
experiment-03/
├── spring-petclinic/
│   ├── pom.xml
│   ├── mvnw.cmd
│   └── target/
│       ├── all-dependencies/      # 本次扫描对象
│       └── direct-dependencies/   # 后续对照实验
├── reports/
│   ├── project-version.txt
│   ├── dependency-tree.txt
│   ├── effective-pom.xml         # 待确认
│   ├── dependency-files.csv      # 待确认
│   ├── dependency-check-report.json
│   ├── dependency-check-report.html # 待确认
│   ├── scan.log
│   └── vulnerability-records.csv # 可补充
└── reports-direct/               # 后续对照实验
```

建议将本文保存到 `DependencyCheck/practice/docs/spring-petclinic-sca-experiment.md`，并保存项目版本、关键输出及报告截图。公开分享前删除或替换本地路径、密钥、公司内部信息等敏感内容；不要上传本地漏洞数据库、未经检查的完整日志或第三方 JAR 集合。

## 20. 参考资料

- Spring PetClinic 固定提交：https://github.com/spring-projects/spring-petclinic/tree/d8fcd11e677102a795326ef73df09b50a646f849
- Dependency-Check：https://github.com/dependency-check/DependencyCheck
- CLI 参数：https://dependency-check.github.io/DependencyCheck/dependency-check-cli/arguments.html
- Maven dependency:tree：https://maven.apache.org/plugins/maven-dependency-plugin/tree-mojo.html
- Maven dependency:copy-dependencies：https://maven.apache.org/plugins/maven-dependency-plugin/copy-dependencies-mojo.html
- Apache Tomcat 安全公告：https://tomcat.apache.org/security-10.html
- NVD 目标漏洞：https://nvd.nist.gov/vuln/detail/CVE-2024-50379

本文依据本次对话中用户提供的 Git、Maven 和 PowerShell 实际输出整理。未直接读取用户本地 JSON、HTML 或日志文件；新增的核查、导出及对照命令均为可复现步骤，而不是已执行结果。
