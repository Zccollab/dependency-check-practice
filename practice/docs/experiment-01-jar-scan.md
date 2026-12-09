# Dependency-Check 单 JAR 漏洞扫描实验

## 1. 实验概述（Overview）

| 项目 | 内容 |
|---|---|
| 实验编号 | EXP-01 |
| 实验日期 | 2026-12-08 |
| 实验名称 | 单 JAR 已知漏洞检测实验 |
| 扫描工具 | OWASP Dependency-Check |
| 工具版本 | 13.0.1-SNAPSHOT |
| 使用方式 | Command Line Interface（CLI） |
| 实验状态 | 进行中 |

## 2. 实验目的（Objectives）

本实验旨在验证 Dependency-Check 的基础漏洞检测功能，确认工具能够利用本地漏洞数据库，对存在已知安全漏洞的 Java 第三方组件进行分析，并生成相应的漏洞扫描报告。

具体目标如下：

- 验证 CLI 基础扫描功能。
- 验证 JAR 文件读取及证据提取能力。
- 验证软件组件名称及版本识别能力。
- 验证 CPE 识别与 NVD 漏洞匹配能力。
- 验证 HTML 和 JSON 报告生成功能。
- 分析预期检测结果与实际检测结果之间的差异。

本实验不涉及漏洞利用、漏洞修复验证及 Maven Plugin 集成。

## 3. 实验环境（Environment）

| 配置项 | 配置内容 |
|---|---|
| 操作系统 | Windows 11 |
| Java 环境 | JDK 25.0.5 |
| 构建工具 | Maven Wrapper |
| 开发工具 | Visual Studio Code |
| 命令行环境 | PowerShell |
| Dependency-Check 版本 | 13.0.1-SNAPSHOT |
| 漏洞数据库 | H2 |
| 主要漏洞数据来源 | NVD |
| 数据存储路径 | D:\实习\dependency-check-data |
| 扫描报告格式 | HTML、JSON |

实验使用已初始化的本地漏洞数据库，并通过 `--noupdate` 禁止自动数据更新，以减少实验之间的数据变化。

## 4. 实验样本筛选方法（Sample Selection）

为保证实验的可复现性及预期结果的可靠性，采用 GitHub Advisory Database、NVD 和 Maven Central 三个平台进行交叉验证。

### 4.1 筛选标准

1. 存在明确的 CVE 编号。
2. GitHub Advisory 提供明确的 Maven 组件坐标。
3. NVD 存在明确的 CPE 匹配配置。
4. 漏洞受影响版本范围明确。
5. Maven 仓库存在对应版本的 JAR 文件。
6. 实验版本处于漏洞受影响范围内。
7. 可以通过静态扫描完成实验，无需运行存在漏洞的软件。

### 4.2 筛选流程

GitHub Advisory → 确认漏洞及 Maven 坐标 → NVD 验证 CPE 和受影响版本 → Maven Central 获取 JAR → Dependency-Check 扫描 → 实际结果验证。

## 5. 实验一：Spring WebFlux 漏洞检测（EXP-01-A）

### 5.1 样本信息

| 属性 | 内容 |
|---|---|
| 软件名称 | Spring WebFlux |
| Group ID | org.springframework |
| Artifact ID | spring-webflux |
| Version | 6.2.12 |
| 文件名称 | spring-webflux-6.2.12.jar |
| 文件大小 | 1,016,835 Bytes |
| 目标漏洞 | CVE-2026-47892 |
| SHA-256 | 5f7205d786faa31ecd95bb0f1efca0ff0d386c0fcd9dae64e2bb1ff87308581e |

### 5.2 预期结果

Dependency-Check 能够正确识别 Spring WebFlux 6.2.12，并通过本地漏洞数据库检出 CVE-2026-47892。

### 5.3 扫描命令

    .\cli\target\release\bin\dependency-check.bat `
      --project "EXP-01 Spring WebFlux" `
      --scan "D:\实习\sca-experiments\experiment-01\samples\spring-webflux-6.2.12.jar" `
      --data "D:\实习\dependency-check-data" `
      --noupdate `
      --format HTML `
      --format JSON `
      --prettyPrint `
      --out "D:\实习\sca-experiments\experiment-01\reports" `
      --log "D:\实习\sca-experiments\experiment-01\reports\scan.log"

### 5.4 实际检测结果

| 验证项目 | 实际结果 |
|---|---|
| JAR 文件读取 | 成功 |
| 扫描依赖数量 | 1 |
| 文件哈希计算 | 成功 |
| Vendor Evidence | 成功提取 |
| Product Evidence | 成功提取 |
| Version Evidence | 正确识别 6.2.12 |
| CPE 识别 | 成功 |
| PURL | 未输出 |
| 目标 CVE | 未检出 |
| 其他漏洞记录 | 未输出 |
| HTML 报告 | 成功生成 |
| JSON 报告 | 成功生成 |

### 5.5 分析器运行情况

| Analyzer | 耗时 | 运行情况 |
|---|---:|---|
| Central Analyzer | 30 秒 | 执行完成 |
| Hint Analyzer | 0 秒 | 执行完成 |
| CPE Analyzer | 1 秒 | 执行完成 |
| NVD CVE Analyzer | 0 秒 | 执行完成 |
| Vulnerability Suppression Analyzer | 0 秒 | 执行完成 |
| Sonatype OSS Index Analyzer | — | 缺少认证凭证，被禁用 |

日志中未发现明确的核心分析器执行异常。分析器执行完成并不代表其识别结果一定正确。

### 5.6 异常分析

Dependency-Check 实际识别出的 CPE 为：

    cpe:2.3:a:pivotal_software:spring_framework:6.2.12:*:*:*:*:*:*:*

根据前期查询的目标漏洞信息，CVE-2026-47892 对应的厂商及产品标识为：

    vmware:spring_framework

两者存在厂商标识差异。

| 字段 | 实际识别 | 目标漏洞匹配规则 |
|---|---|---|
| Vendor | pivotal_software | vmware |
| Product | spring_framework | spring_framework |
| Version | 6.2.12 | 处于受影响范围 |

进一步检查 JSON 报告发现，Hint Analyzer 提供了置信度为 HIGHEST 的 pivotal software 厂商证据。

因此，初步推测 CPE 厂商标识不一致可能是目标漏洞未检出的原因。

目前尚未排除以下因素：

- 本地漏洞数据库的目标记录或匹配规则不完整。
- CPE 识别或关联机制存在差异。
- 内置或远程漏洞抑制规则影响检测结果。

该问题暂时归类为疑似漏报（Suspected False Negative），尚未确认根本原因。

### 5.7 实验结论

Spring WebFlux 实验成功完成了文件读取、证据提取、组件版本识别及报告生成。

但未检测到预期漏洞 CVE-2026-47892，因此目标漏洞检测未达到实验预期。

本实验结果予以保留，后续通过其他已知漏洞样本进一步验证基础检测功能。

## 6. 实验二：Apache Zeppelin 漏洞检测（EXP-01-B）

### 6.1 样本信息

| 属性 | 内容 |
|---|---|
| 软件名称 | Apache Zeppelin |
| Group ID | org.apache.zeppelin |
| Artifact ID | zeppelin-jdbc |
| Version | 0.11.0 |
| 文件名称 | zeppelin-jdbc-0.11.0.jar |
| 目标漏洞 | CVE-2024-31864 |
| 漏洞类型 | Code Injection |
| CWE | CWE-94 |
| CVSS 3.1 | 9.8（CISA ADP） |
| NVD 发布日期 | 2024-04-10 |
| NVD 分析状态 | Modified After Enrichment |
| 受影响版本 | 0.11.1 之前 |
| 文件大小 | 待填写 |
| SHA-256 | 待填写 |

### 6.2 样本选择依据

NVD 中存在明确的 Known Affected Software Configurations，其 CPE 匹配规则为：

    cpe:2.3:a:apache:zeppelin:*:*:*:*:*:*:*:*

版本上限为 0.11.1（不包含）。

GitHub Advisory 中记录的受影响 Maven 组件为 org.apache.zeppelin:zeppelin-jdbc。

本实验选取 0.11.0 版本，该版本处于已知漏洞影响范围内。

相比 Spring WebFlux 样本，本实验具有更加明确的软件产品标识与版本匹配依据。

### 6.3 样本下载

    curl.exe -fL "https://repo.maven.apache.org/maven2/org/apache/zeppelin/zeppelin-jdbc/0.11.0/zeppelin-jdbc-0.11.0.jar" -o "D:\实习\sca-experiments\experiment-01-zeppelin\samples\zeppelin-jdbc-0.11.0.jar"

### 6.4 样本验证

检查文件大小：

    Get-Item "D:\实习\sca-experiments\experiment-01-zeppelin\samples\zeppelin-jdbc-0.11.0.jar" |
    Select-Object Name, Length

计算文件 SHA-256：

    Get-FileHash "D:\实习\sca-experiments\experiment-01-zeppelin\samples\zeppelin-jdbc-0.11.0.jar" -Algorithm SHA256

验证 JAR 文件结构：

    jar tf "D:\实习\sca-experiments\experiment-01-zeppelin\samples\zeppelin-jdbc-0.11.0.jar"

### 6.5 扫描命令

    .\cli\target\release\bin\dependency-check.bat `
      --project "EXP-01-B Apache Zeppelin" `
      --scan "D:\实习\sca-experiments\experiment-01-zeppelin\samples\zeppelin-jdbc-0.11.0.jar" `
      --data "D:\实习\dependency-check-data" `
      --noupdate `
      --format HTML `
      --format JSON `
      --prettyPrint `
      --out "D:\实习\sca-experiments\experiment-01-zeppelin\reports" `
      --log "D:\实习\sca-experiments\experiment-01-zeppelin\reports\scan.log"

### 6.6 CLI 参数说明

| 参数 | 功能 |
|---|---|
| --project | 设置实验项目名称 |
| --scan | 指定扫描对象 |
| --data | 指定本地漏洞数据库目录 |
| --noupdate | 禁止自动数据更新 |
| --format | 指定报告输出格式 |
| --prettyPrint | 格式化结构化报告 |
| --out | 指定报告输出目录 |
| --log | 指定日志文件路径 |

### 6.7 预期检测结果

- 成功读取 zeppelin-jdbc-0.11.0.jar。
- 正确识别组件及版本。
- 匹配 apache:zeppelin 对应的 CPE。
- 检出 CVE-2024-31864。
- 生成 HTML 和 JSON 格式的扫描报告。

### 6.8 实际结果验证

读取 JSON 报告：

    $reportZeppelin = Get-Content "D:\实习\sca-experiments\experiment-01-zeppelin\reports\dependency-check-report.json" -Encoding UTF8 -Raw | ConvertFrom-Json

检查 CPE：

    $reportZeppelin.dependencies.vulnerabilityIds |
    Select-Object id, confidence

检查漏洞信息：

    $reportZeppelin.dependencies.vulnerabilities |
    Select-Object name, severity, source

精确查询目标漏洞：

    $reportZeppelin.dependencies.vulnerabilities |
    Where-Object { $_.name -eq "CVE-2024-31864" } |
    Select-Object name, severity, source

### 6.9 实验结果

| 验证指标 | 预期结果 | 实际结果 |
|---|---|---|
| 输入 JAR 数量 | 1 | 待填写 |
| 组件版本 | 0.11.0 | 待填写 |
| CPE Vendor | apache | 待填写 |
| CPE Product | zeppelin | 待填写 |
| 目标 CVE | CVE-2024-31864 | 待填写 |
| 漏洞总数 | 不预设 | 待填写 |
| HTML 报告 | 成功生成 | 待填写 |
| JSON 报告 | 成功生成 | 待填写 |
| 程序退出状态 | 0 | 待填写 |
| 扫描耗时 | 不预设 | 待填写 |
| 实验结论 | 检出目标漏洞 | 待验证 |

## 7. 实验结果对比（Comparison）

| 对比指标 | Spring WebFlux | Apache Zeppelin |
|---|---|---|
| 实验编号 | EXP-01-A | EXP-01-B |
| 组件版本 | 6.2.12 | 0.11.0 |
| 目标 CVE | CVE-2026-47892 | CVE-2024-31864 |
| 文件读取 | 成功 | 待填写 |
| 版本识别 | 成功 | 待填写 |
| CPE 匹配 | 存在厂商差异 | 待填写 |
| 目标漏洞检测 | 未检出 | 待填写 |
| 报告生成 | 成功 | 待填写 |
| 实验结论 | 疑似漏报 | 待验证 |

两个实验使用相同的 Dependency-Check 版本、本地漏洞数据库及主要扫描配置，通过更换测试样本验证工具的基础漏洞检测能力。

## 8. 实验总结（Conclusion）

目前已验证 Dependency-Check 的 CLI 扫描流程、JAR 证据提取、组件版本识别及报告生成功能。

Spring WebFlux 实验未检出预期漏洞，初步分析发现 CPE 厂商标识可能存在匹配差异。

Apache Zeppelin 实验用于进一步验证基于本地 NVD 数据库的已知漏洞检测能力。

最终基础漏洞检测结论将在 Apache Zeppelin 实际扫描结果得到确认后补充。

## 9. 后续工作（Next Steps）

- 完成 Apache Zeppelin 实验结果验证。
- 整理单 JAR 扫描实验成果。
- 准备完整 Maven 测试项目。
- 验证多组件及传递依赖漏洞检测能力。
- 完善 Dependency-Check 基础使用文档。

## 10. 参考资料（References）

1. Dependency-Check 官方文档  
   https://dependency-check.github.io/DependencyCheck/

2. Dependency-Check CLI Arguments  
   https://dependency-check.github.io/DependencyCheck/dependency-check-cli/arguments.html

3. Dependency-Check Hints  
   https://dependency-check.github.io/DependencyCheck/general/hints.html

4. NVD — CVE-2026-47892  
   https://nvd.nist.gov/vuln/detail/CVE-2026-47892

5. NVD — CVE-2024-31864  
   https://nvd.nist.gov/vuln/detail/CVE-2024-31864

6. GitHub Advisory — Apache Zeppelin  
   https://github.com/advisories/GHSA-66j8-c83m-gj5f

7. Maven Central — Apache Zeppelin JDBC 0.11.0  
   https://central.sonatype.com/artifact/org.apache.zeppelin/zeppelin-jdbc/0.11.0