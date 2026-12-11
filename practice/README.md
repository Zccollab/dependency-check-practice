# Dependency-Check — SCA Practice Project

基于 OWASP Dependency-Check 的软件成分分析、功能验证、复杂工程适配及软件封装实践项目。

## 1. 项目简介（Project Overview）

本项目以 OWASP Dependency-Check 为基础，围绕软件成分分析（Software Composition Analysis，SCA）开展基础功能验证、依赖识别、漏洞匹配、多数据源检测及复杂工程适配研究。

通过不同类型的开源测试工程，验证 Dependency-Check 在实际软件工程中的依赖分析及漏洞检测能力，并为后续软件封装、便携化、本地端及 Web 端开发提供技术基础。

当前阶段以原始软件运行及功能验证为主，不主动修改 Dependency-Check 核心源码。

## 2. 项目目标（Project Objectives）

- 第一阶段（12/07-12/11）基础代码运行及测试（周报：（周报：[第一周周报](notes/第一周周报.md)）。
- 第二阶段
- 第三阶段
- 第四阶段
  

## 3. 技术栈（Technical Stack）
- 第一阶段技术
  
| Category | Technology |
|---|---|
| Programming Language | Java |
| Build Tools | Maven / Gradle |
| Security Analysis | OWASP Dependency-Check |
| Vulnerability Sources | NVD / Sonatype OSS Index |
| Component Identification | GAV / CPE / PURL / SHA256 |
| Automation | PowerShell |
| Version Control | Git / GitHub |
| Documentation | Markdown |
| Report Formats | HTML / JSON / CSV |
| Development Environment | Windows / VS Code |

## 4. 项目结构（Project Structure）

```text
DependencyCheck/
├── cli/                        # 命令行接口模块
├── core/                       # 核心分析模块
├── utils/                      # 公共工具模块
├── maven/                      # Maven 插件模块
├── practice/
│   ├── README.md               # 实习项目总览
│   ├── docs/                   # 使用文档及实验报告
│   ├── scripts/                # 实验辅助脚本
│   └── notes/                  # 工作周报及学习记录
├── pom.xml
└── README.md                   # 原项目官方文档
```

原始 Dependency-Check 工程与实践工作产出相互独立。

实践相关文档及辅助脚本主要存放于 `practice/` 目录。

## 5. 快速开始（Quick Start）

### 5.1 环境要求

- Git
- 兼容当前工具版本的 Java Development Kit
- Maven 或 Maven Wrapper
- PowerShell
- 可访问相关依赖仓库及漏洞数据库的网络环境

### 5.2 构建软件

在 Dependency-Check 根目录执行：

```powershell
.\mvnw.cmd install "-DskipTests=true" "-DskipITs=true"
```

上述命令用于构建软件及生成 CLI 运行产物，不代表完整自动化测试套件已经通过。

### 5.3 验证软件版本

```powershell
.\cli\target\release\bin\dependency-check.bat --version
```

### 5.4 执行基础扫描

完成漏洞数据库初始化后，执行：

```powershell
.\cli\target\release\bin\dependency-check.bat `
    --project "Example Project" `
    --scan "PATH_TO_DEPENDENCIES" `
    --data "PATH_TO_DATABASE" `
    --noupdate `
    --format HTML `
    --format JSON `
    --out "PATH_TO_REPORTS"
```

请将示例路径替换为实际路径。

具体的完整环境配置、数据库初始化、OSS Index 认证及扫描操作说明参见：

## 软件使用文档（User Guide）

- [Dependency-Check 完整使用指南](docs/dependency-check-user-guide.md)

## 6. 功能验证（Functional Validation）
-第一阶段验证
| Function | Status |
|---|---|
| CLI 基础运行 | PASS |
| NVD 漏洞检测 | PASS |
| Maven 工程适配 | PASS |
| Gradle 工程适配 | PASS |
| 依赖身份识别 | 核心通过 |
| 依赖树对照 | 核心通过 |
| 直接及传递依赖检测 | PASS |
| OSS Index 联合检测 | PASS |
| 漏洞匹配验证 | PASS WITH LIMITATIONS |
| 潜在误报分析 | 已开展 |
| 项目级漏洞去重 | PASS |
| 组件级漏洞去重 | PASS |
| 数据源级漏洞去重 | PASS |
| 阿里开源技术栈适配 | 准备阶段 |
| 完整多模块工程扫描 | 待验证 |
| 跨模块漏洞归属及去重 | 待验证 |
| 软件封装 | Planned |
| 本地端与 Web 端开发 | Planned |

上述验收状态基于当前测试工程及实际实验范围，不代表所有应用场景均已完成验证。

## 7. 实验成果（Experimental Results）

### 7.1 测试工程

| Experiment | Project | Build Tool | Focus | Status |
|---|---|---|---|---|
| Experiment-03 | Spring PetClinic | Maven | 基础功能及完整依赖扫描 | 核心完成 |
| Experiment-04 | Damn Vulnerable Spring Boot App | Gradle | 组件身份识别及误报分析 | 核心完成 |
| Experiment-05 | Spring Cloud Alibaba | Maven | 阿里技术栈适配及多模块扫描 | 准备阶段 |

### 7.2 核心实验数据

| Metric | Experiment-03 | Experiment-04 | Experiment-05 |
|---|---:|---:|---|
| Runtime Dependencies | 88 | 44 | Pending |
| Direct Dependencies | 14 | 7 | Pending |
| Transitive Dependencies | 74 | 37 | Pending |
| Direct-only Unique CVEs | 9 | 20 | Pending |
| NVD Unique CVEs | 109 | 181 | Pending |
| OSS Index Additional CVEs | 66 | 56 | Pending |
| Combined Unique CVEs | 175 | 237 | Pending |
| Combined Vulnerability Records | 485 | 468 | Pending |
| Component Duplicate Records | 0 | 0 | Pending |
| Source Duplicate Records | 0 | 0 | Pending |

上述漏洞数量为指定实验条件下的工具报告结果，不代表经过完整人工验证的真实漏洞总数。

### 7.3 当前主要研究成果

- 验证了完整运行时依赖扫描的重要性。
- 验证了 NVD 与 OSS Index 联合检测的报告补充能力。
- 观察到组件身份识别差异对漏洞匹配结果的影响。
- 分析了 Maven Central 查询异常及潜在跨产品误报。
- 验证了项目级、组件级及数据源级漏洞统计口径。
- 观察并分析了 Main / Related 组件归并变化对漏洞记录数量的影响。

### 7.4 Spring Cloud Alibaba 适配准备

第三个实验采用 Spring Cloud Alibaba 2023.0.1.2 完整工程。

当前已完成递归模块结构识别：

| Metric | Result |
|---|---:|
| Tracked POM Files | 73 |
| Discovered Project Records | 71 |
| First-level Modules | 5 |
| POM Packaging Projects | 9 |
| JAR Packaging Projects | 62 |
| Maximum Module Depth | 3 |

后续将重点验证完整工程依赖解析、多模块聚合扫描、跨模块共享依赖、漏洞归属及跨模块去重。

当前尚未完成正式漏洞扫描。

## 8. 文档导航（Documentation）

### 软件使用文档

- [Dependency-Check 使用指南](docs/dependency-check-user-guide.md)

### 实验报告

- [Experiment-03 — Spring PetClinic](docs/spring-petclinic-sca-experiment.md)
- [Experiment-04 — Damn Vulnerable Spring Boot App](docs/damn-vulnerable-spring-boot-app-sca-experiment.md)
- Experiment-05 — Spring Cloud Alibaba（准备阶段）

### 工作记录

- [第一周工作周报](notes/第一周周报.md)

### 后续文档

- 第二周工作计划
- 多模块工程实验报告
- 三个测试工程横向对照报告
- 软件架构分析文档
- 软件封装设计文档

## 9. 开发路线（Development Roadmap）

### Phase 1 — 基础功能运行与实验验证

- [x] Dependency-Check 环境配置
- [x] 基础软件构建及 CLI 运行
- [x] Maven 工程测试
- [x] Gradle 工程测试
- [x] NVD 与 OSS Index 联合检测
- [x] 漏洞匹配及潜在误报研究
- [x] 基础漏洞去重验证
- [x] Spring Cloud Alibaba 项目选型及模块识别
- [ ] 完整多模块工程适配验证
- [ ] 三个测试工程最终横向对照
- [ ] 完整使用文档验收

### Phase 2 — 软件架构研究与封装设计

- [ ] Dependency-Check 核心架构分析
- [ ] 分析器执行流程研究
- [ ] 扫描任务接口设计
- [ ] 配置及凭据管理
- [ ] 报告解析及漏洞数据模型设计

### Phase 3 — 软件封装与便携化

- [ ] 运行环境封装
- [ ] 本地扫描任务管理
- [ ] 数据库初始化及更新管理
- [ ] 统一配置管理
- [ ] 异常处理及日志管理

### Phase 4 — 应用开发

- [ ] 本地端操作界面
- [ ] Web 端扫描管理
- [ ] 漏洞结果可视化
- [ ] 依赖树展示
- [ ] 多项目及多模块管理
- [ ] 软件测试及交付

后续阶段根据实际开发要求及导师指导进行调整。

## 10. 安全说明（Security Considerations）

- 不在公开仓库中保存 NVD API Key 或 Sonatype 认证凭据。
- 上传实验报告及日志前进行敏感信息检查。
- 漏洞扫描结果需要结合实际组件版本及使用场景进行复核。
- 项目级漏洞去重不能替代组件级及模块级漏洞关联管理。
- 漏洞检测结果不等同于漏洞实际可利用性。

## 11. 参考资料（References）

- [OWASP Dependency-Check GitHub](https://github.com/dependency-check/DependencyCheck)
- [Dependency-Check 官方文档](https://dependency-check.github.io/DependencyCheck/)
- [National Vulnerability Database](https://nvd.nist.gov/)
- [Sonatype Guide](https://guide.sonatype.com/)
- [Apache Maven](https://maven.apache.org/)
- [Gradle](https://gradle.org/)
- [Spring PetClinic](https://github.com/spring-projects/spring-petclinic)
- [Damn Vulnerable Spring Boot App](https://github.com/kiview/damn-vulnerable-spring-boot-app)
- [Spring Cloud Alibaba 2023.0.1.2](https://github.com/alibaba/spring-cloud-alibaba/tree/2023.0.1.2)

---

**Current Stage:** Basic Functional Validation and Multi-module Adaptation Preparation

**Last Updated:** 2026-12-11