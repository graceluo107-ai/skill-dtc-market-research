# 跨境 DTC 选品调研

> Skill 名称：`dtc-market-research` · 分类：调研与定位  
> 本仓库只包含这一项 Skill，可单独下载安装。

[下载本技能 ZIP](https://github.com/graceluo107-ai/skill-dtc-market-research/archive/refs/heads/main.zip) · [查看 Skill 原文](skills/dtc-market-research/SKILL.md) · [返回团队技能目录](https://github.com/graceluo107-ai/codex-team-skills/blob/main/SKILLS.zh-CN.md)

## 这个技能有什么用

- 研究市场与竞品。
- 分析痛点和利润假设。
- 梳理合规、营销和物流。

## 什么时候用

当你需要“研究市场与竞品”并希望得到有来源的 DTC 选品调研报告时，使用这个 Skill。先提供已有事实；缺少的数据应明确说明，不能把假设写成产品事实。

## 使用前准备什么

产品资料、市场、成本信息和研究范围。

## 可以得到什么

有来源的 DTC 选品调研报告。具体格式和深度会根据提供的材料与当前可用工具调整，不保证销量、排名或转化提升。

## 在 Codex 中这样说

~~~text
使用 dtc-market-research skill，调研园艺跪凳在美国做 DTC 独立站的机会。
~~~

## 单独安装到 Codex

### 方法一：让 Codex 安装（推荐）

把下面这句话完整复制到 Codex：

~~~text
使用 skill-installer，从 https://github.com/graceluo107-ai/skill-dtc-market-research/tree/main/skills/dtc-market-research 安装 dtc-market-research。
~~~

需要当前 Codex 提供 skill-installer 及网络访问。已有同名 Skill 时应检查现有版本，不直接覆盖。

### 方法二：Windows 下载后安装

1. 点击上方“下载本技能 ZIP”，或绿色 Code → Download ZIP。
2. 解压全部文件。
3. 双击 `Install-Windows.cmd`。本仓库的安装器只会安装 **dtc-market-research**。
4. 开始一个新的 Codex 任务；未刷新时重新打开 Codex。

默认安装到当前用户的 `~/.codex/skills/dtc-market-research`；若设置了 `CODEX_HOME`，使用其 `skills` 子目录。已有同名 Skill 会跳过。不要只复制 SKILL.md，脚本、references 和 assets 也可能是必需文件。

如需手动运行：

~~~powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-Skills.ps1
~~~

### 方法三：macOS / Linux

~~~sh
python3 install.py
~~~

Python 安装器要求 Python 3.9 或更高版本。也可以把 `skills/dtc-market-research` 文件夹完整复制到 Codex 的用户 Skills 目录。

## 工具和账号依赖

写作和规划可基于已提供的材料完成；涉及实时研究、数据获取或外部系统操作时，需要团队成员自己的工具、账号与权限。不会携带原电脑的登录信息。

## 文件与检查

- `skills/dtc-market-research/`：完整 Skill 目录，包含此技能自带的脚本、参考资料或素材。
- `manifest.json`：仅本技能的文件清单和 SHA-256；安装前逐项检查。
- `Install-Windows.cmd` / `Install-Skills.ps1`：Windows 安装入口。
- `install.py`：macOS/Linux 或其他 Python 环境的安装入口。
- 本次检查范围是文件完整性、安装和 Skill 格式；没有声称逐一运行全部业务任务。
- 未包含 API key、登录状态、Codex 聊天历史或本机虚拟环境。

## 来源与许可

这是团队分发与中文说明副本，不把上游作者内容声明为团队原创。保留 Skill 内的 LICENSE、UPSTREAM-LICENSE、NOTICE 及相关声明；不同文件按各自适用许可使用。本仓库不对第三方代码统一重新授权。
查看 [第三方声明](THIRD-PARTY-NOTICES.md)。原始英文/中文指令在 [SKILL.md](skills/dtc-market-research/SKILL.md)。
