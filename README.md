# 空间备份 · 2026-11-25

备份了账号里现有的 4 个空间（目录里查到的全部）。空间本身跟着账号走，换号码不影响；这份是数据快照，万一账号出问题，按这里面的内容可以重建。

## 文件清单

| 文件 | 空间 | 内容 |
|---|---|---|
| xianyu-monitor/xianyu-monitor.json | 闲鱼智能监控系统 | 2 个任务、7 条符合结果、20 条运行日志、0 个账号 |
| muse-skills/muse-skills-300.json | Muse 技能库 · 300 条 | 300 条技能完整目录 + 分类 + 你的笔记/收藏/已试状态 |
| muse-skills/muse-skills-user-state.md | Muse 技能库 · 300 条 | 只有你的个人标记（2 条笔记：001 京东保价、144 12306 抢票） |
| overseas-platforms/overseas-platforms.json | 出海搞钱平台收藏 | 主攻 3 个：Reddit、TikTok Creative Center、Product Hunt；打卡和笔记为空 |
| airport-residential-ip/airport-residential-ip.json | 万人机场爆改家宽 IP | 清单全未勾选、配置为空 |

## 恢复方法

- 技能库目录来自 GitHub（jasonbitsmith/muse-skills），可以重新同步；你的笔记、收藏、已试状态在 muse-skills/muse-skills-user-state.md 里，照着重新填就行。
- 闲鱼的任务和 7 条结果都在 xianyu-monitor/xianyu-monitor.json 里，含链接、价格、评分和理由，重建任务后把结果重新记入即可。
- 出海的主攻 3 个在 overseas-platforms/overseas-platforms.json 里。
- 机场空间备份时是空的，不用恢复。

## 另外的官方备份

Muse 设置 → Data controls → Download your agent data，可以导出一份账号数据。建议换号前也做一份。
