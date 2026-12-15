# codereview-skills 技能维护指南

## 1. 职责与边界

本库维护审查上下文、规则、扫描、分诊和修复验证。保留官方技能与插件分工。只读审查不隐含执行修复或上传代码。

## 2. 技能命名

- 统一采用小写 ASCII 字母、数字和单个短横线，长度为 1–64 个字符。首尾用字母或数字，禁止连续短横线、宿主前缀和重复的技术前缀。
- 按语言、框架、产品或领域确定一个范围，再写技术或任务。仅在版本影响选用时单独分词，产品固有数字保留。组件用法省略 `-use`，能力用具体动作或职责表达，`patterns` 只用于模式。
- 使用 `codereview-<审查阶段>`，保持五个独立工作流的边界。
- 本库示例为 `codereview-scan`、`codereview-fix-verify`。

## 3. 目录与事实来源

以 `skills/<name>/SKILL.md` 为入口，目录名与 YAML 的 `name` 完全一致。根目录 `README.md` 描述对外用法。沿用现有说明与校验脚本，不因命名调整初始化规格工具。

## 4. 内容与引用

- `description` 用一行说明适用任务和触发条件。入口少于 500 行，更严格的库内要求优先。长资料、示例和脚本分别放在本技能的 `references/`、`examples/`、`scripts/`。保留来源和许可。
- 技能应能单独安装。内部资源可用相对路径，跨技能禁止引用兄弟目录。挂载脚本按 `/mnt/skills/user/<name>/scripts/` 引用。需要交给本库其他技能时，写出真实标识和对应安装命令，例如 `npx skills add full-stack-skills/codereview-skills --skill codereview-scan`。

## 5. 新增、改名与兼容

- 先对照本库及同一集合的技能名和触发场景，避免同名或重复职责。改名记录旧名到新名的映射，移动原目录并修改声明。
- 沿用 `.claude-plugin/plugin.json` 的默认目录发现方式，同步验证脚本，并更新现有索引、`agents/openai.yaml` 的显式调用、示例、脚本路径、测试及跨库引用。保留真实依赖名、命令、配置键、上游链接和历史归档。

## 6. 验证与交付

在库根目录运行 `python3 scripts/lint_skills.py`。核对名称唯一性、目录与声明、登记范围和引用，再验证受影响的示例。交付时列出名称变化、已做的验证和需下游迁移的调用。安装、提交与发布按授权执行。

### codereview-skills 维护边界

- 本仓只维护五个可独立安装的通用工作流技能。不要复制或改写 Alibaba 官方 `open-code-review`、`open-code-review-delegate` 技能；插件仓以固定上游版本引用它们。
- 不在本仓实现 OCR 引擎、宿主 Hook、提交授权、Git 暂存快照或最终门禁。插件专属 harness 在 `full-stack-plugins-repositories/codereview-plugin` 维护。
- 技能内容变更后运行 `python3 scripts/lint_skills.py`，并从工作区根目录运行 `./scripts/evaluate-package.sh codereview-skills`。不得以 TRACE 分数替代真实任务验收。
- 发布版本使用新 tag；不得移动已发布 tag。不要在技能中默认安装/升级 OCR、调用模型、发送代码、修改规则或自动提交。
- Markdown、注释与提交消息使用中文；技能 frontmatter `name` 与目录名一致，`SKILL.md` 小于 500 行，引用文件只链接本技能内部资源。
