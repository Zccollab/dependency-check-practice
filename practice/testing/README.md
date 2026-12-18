# Dependency-Check 兼容性测试

[13.1.0 测试计划](cases/compatibility/test-plan.md) 保留了早期的 Data Feed 验收项。第五项实际使用 OSS Index，尚无 Data Feed 导入结论。

| 版本 | 用例 | 实测结果 |
|---|---|---|
| 9.0.0 | [001 · JDK 21 构建](cases/compatibility/TC-COMP-001.md) | Core 构建成功 |
| 9.0.0 | [002 · NVD 更新](cases/compatibility/TC-COMP-002.md) | 独立请求返回 200，Core 更新返回 403，未能验证数据解析 |
| 13.1.0 | [003 · JDK 25 构建与启动](cases/compatibility/TC-COMP-003.md) | 七个模块构建成功，CLI 版本和帮助命令正常 |
| 13.1.0 | [004 · NVD 更新与入库](cases/compatibility/TC-COMP-004.md) | 更新完成，并通过 H2 查询确认已写入数据 |
| 13.1.0 | [005 · 单 JAR 三组对照](cases/compatibility/TC-COMP-005.md) | NVD、OSS Index、联合扫描分别检出 11、1、11 条，联合报告中目标 CVE 仅出现一次 |

## 证据范围

[按用例查看证据](reports/compatibility/)。扩展名为 `.log` 的文件为节选。未附凭据配置和包含内网地址的截图。001 缺少截图及独立构建结果文件，003 的截图仅对应第二轮。文档中的本机路径供复现时替换。
