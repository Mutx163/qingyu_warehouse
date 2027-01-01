<p align="center">
  <a href="https://github.com/Mutx163/mikcb"><img src="https://raw.githubusercontent.com/Mutx163/mikcb/main/docs/app-icon.svg" width="96" height="96" alt="轻屿课表" /></a>
</p>

<h1 align="center">轻屿课表 · 教务适配</h1>

<p align="center">
  <strong>学校教务导入脚本、学校索引和浏览器调试工具</strong>
</p>

<p align="center">
  <a href="https://github.com/Mutx163/qingyu_warehouse/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Mutx163/qingyu_warehouse/ci.yml?branch=main&amp;label=CI" alt="资源校验状态" /></a>
  <a href="https://github.com/Mutx163/qingyu_warehouse/actions/workflows/sync-upstream.yml"><img src="https://img.shields.io/github/actions/workflow/status/Mutx163/qingyu_warehouse/sync-upstream.yml?branch=main&amp;label=Upstream%20Sync" alt="上游同步状态" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT 许可证" /></a>
</p>

<p align="center">
  <a href="https://163366.xyz/schools.html"><strong>查询适配学校</strong></a> ·
  <a href="https://github.com/Mutx163/mikcb/issues/new?template=warehouse_adapter.yml"><strong>申请适配或反馈问题</strong></a> ·
  <a href="./docs/QUICK_START.md"><strong>开始编写适配</strong></a>
</p>

---

## 查询学校与反馈问题

先在[适配学校列表](https://163366.xyz/schools.html)搜索学校名称。尚未收录，或已有脚本无法导入时，请填写[教务适配请求](https://github.com/Mutx163/mikcb/issues/new?template=warehouse_adapter.yml)，说明学校、教务网址和遇到的问题。

本仓库关闭了 Issues，需求和导入问题统一登记在主应用仓库。提交代码请向[本仓库的 `main` 分支发起 PR](https://github.com/Mutx163/qingyu_warehouse/compare)。

## 参与学校适配

会基本 JavaScript 和浏览器调试，就可以从[快速开始](./docs/QUICK_START.md)入手：

1. 加载[浏览器扩展工作台](./tools/CourseImporterTestTool/README.md)，打开教务网页并自行登录。
2. 在工作台选择学校或新建目标，编辑脚本并运行，核对课程、周次、节次和作息预览。
3. 跑通后整理到 `resources/<folder>/`，维护 `adapters.yaml`，需要时补充 `index/root_index.yaml`。
4. 更新搜索索引，在轻屿课表开发版或自定义仓库中验证导入，再提交 PR。

修改脚本后运行：

```bash
python scripts/build_search_index.py
```

| 文档 | 用途 |
| --- | --- |
| [脚本 API](./docs/SCRIPT_API.md) | Bridge 接口和数据结构 |
| [提交前检查](./docs/ADAPTER_CHECKLIST.md) | 核对课程结果和资源完整性 |
| [贡献指南](./CONTRIBUTING.md) | 提交范围和 PR 说明 |
| [仓库地图](./docs/REPOSITORY_MAP.md) | 目录职责和资源结构 |

### 用 AI 辅助适配

把[一键指令](./.agents/skills/jiaowu-adapter/ONE_LINER.md)中的学校名和教务 URL 填好，交给你的 coding agent。具备浏览器能力的 agent 会先打开教务网站，等待你完成登录，再继续适配与测试。登录由你本人操作，账号密码无需交给 agent。

完整流程见 [jiaowu-adapter skill](./.agents/skills/jiaowu-adapter/SKILL.md)。测试代码只把结果打印到控制台回传。GitHub 访问困难时，可从下面的 GitCode 镜像克隆仓库，再让 agent 读取本地 skill。

## 获取仓库

```bash
# GitHub 主仓库
git clone https://github.com/Mutx163/qingyu_warehouse.git

# GitCode 国内镜像
git clone https://gitcode.com/mutx/qingyu_warehouse.git
```

GitCode 由 GitHub Actions 自动同步，仅用于拉取，最新内容以 GitHub 为准。代码 PR 提交到 GitHub 教务仓库；问题反馈请使用上面的主应用表单。

## 资源结构与上游同步

本仓库 fork 自 [ShiGuangSchedule/shiguang_warehouse](https://github.com/ShiGuangSchedule/shiguang_warehouse)，保留上游资源结构与协议，并维护轻屿需要的扩展。

| 目录 | 内容 |
| --- | --- |
| [`index/`](./index/) | 学校总索引和自动生成的适配器名称搜索索引 |
| [`resources/`](./resources/) | 正式脚本、元数据和通用模板 |
| [`qingyu_only/`](./qingyu_only/) | 轻屿专属的校区、教学楼与分季作息数据，复用正式脚本 |
| [`tools/CourseImporterTestTool/`](./tools/CourseImporterTestTool/) | 脚本调试、Bridge 模拟、结果预览和提交辅助 |
| [`docs/`](./docs/) | 上手、协议和提交说明 |

浏览器扩展负责调试和验证，正式适配结果保存在 `resources/` 与 `index/`。轻屿专属数据放入 `qingyu_only/`，格式与校验方法见[目录说明](./qingyu_only/README.md)。

## 仓库规则

- 优先保持与上游结构兼容
- 不提交账号、Cookie、Token、抓包原始敏感数据
- 不在主分支长期保留临时测试脚本
- 如引用或修改上游已有脚本，请保留来源信息
- 若新增轻屿专用扩展行为，请在文档或 PR 中写明
- 插件工具的说明与桥接能力改动，要同步文档

## 贡献者与致谢

感谢为轻屿教务适配编写脚本、修复问题和维护工具的贡献者。下方复用[主应用首页](https://github.com/Mutx163/mikcb#readme)定期更新的直接贡献者头像。

<a href="https://github.com/Mutx163/qingyu_warehouse/graphs/contributors">
  <img src="https://raw.githubusercontent.com/Mutx163/mikcb/main/docs/contributors/direct.svg" alt="轻屿教务适配仓库直接贡献者" />
</a>

本仓库持续同步[上游适配仓库](https://github.com/ShiGuangSchedule/shiguang_warehouse)，感谢[上游贡献者](https://github.com/ShiGuangSchedule/shiguang_warehouse/graphs/contributors)的学校适配成果。浏览器测试工具参考自 [shiguang_Tester](https://github.com/ShiGuangSchedule/shiguang_Tester)。

## 许可与安全

本仓库采用 [MIT 许可证](./LICENSE)。安全问题请按[安全报告说明](./SECURITY.md)私下报告。
