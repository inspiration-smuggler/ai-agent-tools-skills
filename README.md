# AI Agent 工具与自动化技能

> 自动化工作流、网页抓取、技能发现与安全审查

作者：[inspiration-smuggler](https://github.com/inspiration-smuggler)

一个融合 Skill：在真实生产中打磨出来的七个同类方法合并为一份 `SKILL.md`，
共享同一条主线——先判断值不值得做、先审后用、过程落文件、结果用真实路径
验证、失败可见且有人接管。可直接用于支持 Skill 的 Agent，也可把内容粘贴给
任意大模型当工作手册用。

## 能干什么

- 把重复人工流程拆成触发/处理/输出三段，先算账再搭建，上线靠日志维护；
- 免登录发现并抓取公开网页与社交帖子，扒成干净 Markdown 留档引用；
- 缺能力时先查自有技能库、再全网找候选，核实后提炼成自有技能；
- 安装或运行任何第三方技能/脚本前做安全审查，逐项留结论、四选一决策；
- 用真实输入和实时遥测验证传感器交互原型，避免模拟点击假通过；
- 用任务计划/发现记录/进度记录三件套管住跨步跨天的长任务；
- 按上手/托管/团队三档标准交付 AI 服务包，控制耗时与答疑边界。

## 模块一览

| 模块 | 用途 |
|---|---|
| 1. 自动化工作流搭建 | 重复流程自动化：算账、拆三段、手动跑通留样本、小步上线、日志复盘 |
| 2. 扒网页管线 | 发现层（间接发现 + 多腿并行搜索 + Telegram 资源检索）+ 读取层（直抓 → 浏览器 → 帖子嵌入接口） |
| 3. 技能发现与主动学习 | 候选对比、质量闸门、提炼不照搬、升级门槛、机制剪枝 |
| 4. 第三方技能安全审查 | 全文读完再看脚本，五项重点检查，风险定级，空文件夹试跑 |
| 5. 交互原型真实输入验证 | 真实输入路径、实时遥测、输出消毒与兜底、目标设备验收 |
| 6. 长任务文件化规划 | 三件套建档、进度随手记、中断先读文件、逐项验收收尾 |
| 7. AI 服务包交付 | 上手包/托管包/团队包三档结构、成本控制、退款与答疑边界 |

过长细节在 `references/`：抓取通道明细与实测边界、安全审查逐步清单与记录
模板、服务包三档详细步骤。

## 仓库结构

```
ai-agent-tools-skills/
├── SKILL.md        # 融合技能本体（frontmatter + 七个模块）
├── README.md
├── LICENSE
└── references/
    ├── web-scraping-channels.md
    ├── security-audit-checklist.md
    └── service-package-playbooks.md
```

## 安装与使用

1. 克隆本仓库：`git clone https://github.com/inspiration-smuggler/ai-agent-tools-skills.git`
2. 把整个仓库目录复制到你的 Agent 技能目录即可（一个仓库 = 一个 skill，
   `references/` 一并保留）；
3. 没有 Agent 的，把 `SKILL.md` 全文（需要细节时加对应 `references/` 文件）
   发给大模型并说明任务，同样生效。

## 许可

本仓库采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)（知识共享 署名-非商业性使用 4.0 国际）许可，全文见 [LICENSE](LICENSE)。

- **可以**：下载、学习、个人使用；二次修改后署名分享（须注明作者 inspiration-smuggler 及原仓库链接，并说明所做修改）。
- **不可以商用**：不得将本仓库内容用于商业目的，包括但不限于付费上架、打包售卖、作为商业产品/服务的组成部分或为其引流获利。商用须事先取得作者书面授权。
- 个别方法论源自公开项目再原创重写，文内已标注来源与授权边界，请保留标注。

Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may download, study, use it for personal purposes, and share adaptations with attribution. **Commercial use is prohibited** — including paid listing, resale, or use in commercial products/services — without prior written permission from the author.

### 附加条款 / Additional Terms

以下条款是对 CC BY-NC 4.0 许可的补充说明，用于明确「非商业性使用」的范围与署名方式；如与许可正文有冲突，以许可正文为准。

1. **商用定义从宽**：任何直接或间接以营利为目的的使用均属商用、为本许可所禁止，包括但不限于：付费上架技能市场、打包或拆分售卖、作为付费产品/课程/服务的一部分、通过 SaaS 或托管服务调用、企业或组织内部用于商业项目、以及免费分发但靠广告/带货/返佣等方式引流变现。
2. **禁止换皮**：改名、翻译、改写、摘取部分内容后再分发，仍受本许可约束，不得以此绕过非商业限制。
3. **署名要求**：分享或改编须保留作者名 inspiration-smuggler 与原仓库链接 https://github.com/inspiration-smuggler/ai-agent-tools-skills ，标明所做改动，且不得暗示作者为其背书。
4. **权利保留**：作者保留全部权利，可自行商用本仓库内容并另行授权他人；本许可不授予任何商标权。
5. **商用授权**：商用须事先取得作者书面授权，请通过本仓库的 GitHub Issue 联系。
6. **违规终止**：违反本许可或上述条款，许可自动终止。
7. **免责**：本仓库内容按现状提供，不作任何明示或默示担保。

The following terms supplement the CC BY-NC 4.0 license by clarifying the scope of "NonCommercial" use and the manner of attribution; in case of conflict, the license text prevails.

1. **Broad definition of commercial use**: Any use directly or indirectly for commercial advantage or monetary compensation is prohibited, including but not limited to: paid listing on skill marketplaces, selling the work in whole or in part, incorporating it into paid products/courses/services, invoking it via SaaS or hosted services, internal use by a company or organization for commercial projects, and free distribution monetized through advertising, affiliate sales, or commissions.
2. **No circumvention by rebranding**: Renaming, translating, rewriting, or excerpting parts of the work for redistribution remains subject to this license and may not be used to evade the NonCommercial restriction.
3. **Attribution**: Sharing or adapting must credit the author inspiration-smuggler with a link to https://github.com/inspiration-smuggler/ai-agent-tools-skills , indicate changes made, and must not imply endorsement by the author.
4. **Rights reserved**: The author reserves all rights, including commercial use and separate licensing; no trademark rights are granted.
5. **Commercial licensing**: Commercial use requires prior written permission from the author; contact via a GitHub Issue in this repository.
6. **Termination**: Violation of the license or these terms automatically terminates your rights.
7. **Disclaimer**: The work is provided "as is", without warranty of any kind.

## 更新日志

- **2026-12-27**：许可变更 MIT → CC BY-NC 4.0（可下载使用、署名分享，禁止商用，商用须作者书面授权）。
