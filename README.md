# expression-policy

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**给 Claude Code 和 Codex 的默认表达规范：结论先行、信息充分、去掉无信息的防御性措辞；可随时按会话或单轮暂停。**

独立本地工具，仅依赖 Python 标准库，不需要额外技能、模型调用或 API key。它只约束“怎么表达”，不改变执行模式、工具权限、模型供应商或项目自身要求。

## 解决什么问题

AI 回答常陷入防御性表达：先铺一串免责声明，用“不是 A，而是 B”“这并不意味着”“不能证明”反复对假想质疑划界，结尾再把刚才的话总结一遍，真正有用的判断反而被埋住了。

**效果对比（示例）**：

- **启用前**：需要注意的是，这个问题不能简单地一概而论，它并不意味着缓存配置一定有缺陷，而是更多地反映了连接池在高峰期的行为特征。因此，虽然我们不能仅凭单次日志就得出绝对结论，但总体而言，建议你先排查连接超时设置，这样才能更稳妥地定位根因。
- **启用后**：先查连接池超时设置。当前日志显示高峰期连接等待耗尽，更像是连接池上限偏低而非缓存失效；若调大上限后超时仍在，再查缓存命中率。

本工具将默认表达流程固定为：**理解任务 → 起草 → 清理无信息的防御/机械化措辞 → 核对事实与关键边界 → 交付**。

- 结论先行，再给依据、条件和下一步。
- 删掉针对假想质疑的自我辩护、假对比和空泛收尾，但**不机械禁词**。
- 保留真实限制、负结果、不确定性与证据边界；不为了“有力”而夸大或省略条件。
- 尊重本轮明确指定的文体、语言与精确格式；学术写作时按任务读取附加规则 [rules/academic-writing.md](rules/academic-writing.md)，普通问答保持轻量。

完整规则见 [rules/expression.md](rules/expression.md)；与已有领域/期刊写作框架（如学术论文技能或期刊模板）的分工见 [兼容性说明](docs/rule-compatibility.md)。

## 快速开始

需要 **Python 3.9+**，以及已安装并登录的 Claude Code 与/或 Codex。

**macOS / Linux：**

```bash
git clone https://github.com/Yuwangzhi/expression-policy.git
cd expression-policy
python3 install.py
```

**Windows PowerShell：**

```powershell
git clone https://github.com/Yuwangzhi/expression-policy.git
cd expression-policy
python -X utf8 install.py
& "$env:USERPROFILE\.local\bin\xpctl.cmd" status --client claude --session test
```

安装后**重开已有客户端会话**即可生效（新会话默认开启）。若终端提示找不到 `xpctl`，请使用 `~/.local/bin/xpctl`（Windows：`%USERPROFILE%\.local\bin\xpctl.cmd`）或把该目录加入 `PATH`。

> **Codex 用户注意**：安装器不会自动改写 `config.toml` 的 hook 信任状态。首次安装或 hook 命令变更后，需在 Codex `/hooks` 审阅并信任这三条本地 hook（或运行附带的受限工具 `codex_hook_admin.py`）。详细步骤见 [使用与维护指南](docs/control.md#codex-hook-信任)。

## 在对话里控制

把指令放在消息开头（可接逗号、句号、分号或换行，再接本轮任务）：

| 指令 | 效果 |
| --- | --- |
| `本轮暂停表达规范` | 仅当前轮次暂停；下次真实用户输入自动恢复会话原状态 |
| `暂停表达规范` | 当前会话持续暂停 |
| `恢复表达规范` | 当前会话恢复开启 |
| `隐藏表达提示` | 关闭状态提示标记，规则继续执行 |
| `显示表达提示` | 恢复状态提示标记 |

示例：

```text
本轮暂停表达规范，逐字输出下面的原文。
```

- **严格隔离**：状态按**机器 + 客户端 + 会话**隔离，其他窗口或另一台电脑不受影响；代码块、引用和通知消息中的同名文字不会误触发。
- **状态提示**：自由文本默认带 `【表达规范：开启】` 标记，纯 JSON、CSV、代码或原文直出不插标记。标记只表示开关状态，不代表经过独立语义评审。
- **命令行控制（可选）**：日常只需用上面的对话指令；在脚本或排错场景可使用 `xpctl status|on|off|once|quiet|loud --client claude|codex --session SESSION_ID`（在 hook 运行环境中省略 `--session` 会自动读取 `CLAUDE_SESSION_ID` / `CODEX_THREAD_ID`，缺少真实 ID 时报错，不退化为全局开关）。

## 安装内容与卸载

安装器采用增量修改：只写入自己的运行文件、管理段（`<!-- BEGIN/END expression-policy -->`）和 hooks，保留其他插件、设置和自定义指令，并在 `~/.local/state/expression-policy/backups/` 留存备份。

- 运行与启动器：`~/.local/bin/xpctl`（Windows：`xpctl.cmd`）、`~/.local/share/expression-policy/`
- 可定制规则：`~/.config/expression-policy/rules.md`、`academic-writing.md`、`CONTROL.md`
- 注入位置：`~/.claude/settings.json`、`~/.claude/CLAUDE.md`、`~/.codex/hooks.json`、`~/.codex/AGENTS.md`

```bash
# 升级：拉取新版本后重跑安装器（已手动修改的规则会被保留，不强行覆盖）
git pull --ff-only && python3 install.py

# 卸载：移除 hooks、管理段与运行文件（保留规则和状态；加 --purge 一并清除）
python3 install.py --uninstall          # Windows: python -X utf8 install.py --uninstall
```

## 更多文档

- [使用与维护指南](docs/control.md)：Codex hook 信任与 `codex_hook_admin.py`、与 [Claude–Codex Loop](https://github.com/Yuwangzhi/claude-codex-loop) 共存方式、规则定制与备份恢复。
- [规则分工与兼容性](docs/rule-compatibility.md)：通用表达规则、学术附加规则与项目/期刊既有框架的分工及场景验收清单。

## 开发与验证

```bash
python3 -X utf8 -m unittest discover -s tests -v
```

测试不依赖模型登录、不发付费请求，覆盖会话隔离、单轮暂停、安装幂等、自定义保留、失败回退、CCL 共存及受限 Codex 信任写入。离线测试通过不代表客户端已热加载，部署后仍需在新会话确认 hook 生效。

## 边界与参考

- 规则只约束表达，不替代事实核查、测试、安全审查或项目规范；不承诺规避 AI 检测，不虚构引用、数据或经历。
- 独立整理自 Grice 合作原则、ASD-STE100 清晰表达思路及公开的 Humanizer / anti-defensive-writing 方法，不打包第三方技能，也不宣称符合完整 ASD-STE100 英文标准。
- 接口参考：[Codex hooks](https://learn.chatgpt.com/docs/hooks) · [Claude Code hooks](https://code.claude.com/docs/en/hooks)

[MIT License](LICENSE)。
