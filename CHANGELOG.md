# toolname CHANGELOG

> 本文件由 `matrix-tools/scripts/gen_changelogs.py` 从 git 历史生成，按 tag 切段、取每段内的 conventional commit 渲染。

## [v0.2.2] — 2026-12-27

- 文档：IsJSIdent/Normalize 口径写实为 IdentifierName（#3）

仓库 Stable 纪律只允许 additive（改语义算 breaking）：不改 IsJSIdent /
Normalize 对保留字的放行行为，按 issue 给出的兼容修法把 doc 说清——两者
判/产的是 ECMAScript 标识符**名字**（IdentifierName，可作属性名
host.<净化名>，保留字在属性名位置合法），不排除 class/await/yield 等 16 个
保留字；保留字不能作绑定标识符（var class = 1 是 SyntaxError），把净化名
当绑定/解构/裸名被调用者用的下游须自行避开保留字。
- toolname.go：包注释新增「IdentifierName ≠ 绑定标识符」一节；IsJSIdent /
  Normalize doc 改写并点名保留字口径
- README.md：定位行、规则表、API 段同步该口径与迁移边界
- 回归测试：issue3_test.go 钉住 16 个保留字全部原样放行 + 非法字符对照


## [v0.2.1] — 2026-11-23

- CI：薄调用层加 tag 触发器——打 tag 会跑共享门禁 5 个档位

共享 workflow 是 workflow_call（加不了触发器），触发器只能加在各仓薄调用层——与矩阵其余 13 个模块仓同款。
补上后 tag 事件会多跑一档 matrix-registration：打 tag 的那个仓必须在矩阵登记面内（modules ∪ infraRepos）；toolname 已在第 14 模块登记面内。


## [v0.2.0] — 2026-11-23

### 新增：仓面补齐——README/AGENTS 面 + go 指令对齐 tier0 地板 + CI 切共享薄调用层

本仓 v0.1.0 发版时只落了 go.mod / toolname.go / toolname_test.go / LICENSE / 自写 CI：
没有 README、没有 AGENTS、没有 CHANGELOG，也没有 GitHub Release——已发布的仓缺少
「它是什么、怎么用、怎么改、怎么发」的入口面。
- README.md（新）：定位（tier 0）、规整规则表、API、迁移指引（自 oekit/pkg/toolname
  归位，API 逐字一致）、边界
- AGENTS.md（新）：分层与依赖、API 设计、测试、发版顺序、仓特有纪律
- 包注释：修正迁出后失效的仓内相对指针——docs/api-compat.md 与 api-lifecycle.yaml
  随包迁出后已不含本包；tooldisclose / ptc 补明是 goagent-kernel 的包
- go.mod：go 1.27.4 → 1.26.0（对齐矩阵 tier 0 地板；声明 1.27.4 的模块在 1.26
  工具链上直接编译失败）
- .github/workflows/ci.yml：自写 CI → 共享薄调用层（oagentkit/.github 的 go-ci.yml@main，
  go-version 1.26），门禁规则本体只在 org 规则仓改一处

## [v0.1.0] — 2026-11-22

- toolname v0.1.0：工具名净化原语归位 oagentkit

自 goagent-kernel 经 oekit/pkg 两度迁移：概念域是工具治理（消费方=工具披露
链/程序化工具编排链），家住 oagentkit；oekit 是纯基础设施不认识工具。
API 逐字未变。
