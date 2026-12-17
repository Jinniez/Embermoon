# EMBERMOON 修改日志

每版：日期时间(PT) / commit / 改动 / 回滚点。回滚 = GitHub 仓库 revert 对应 commit，或用该 commit 的 index.html 重新上传。

## 2026-12-17 凌晨
- 01:48 生产 9ff5bf4：小仙子面板两行（帮我选/和 Ember 聊聊），每次点击重置
- 导师页文案：直接聊，不需排盘（三语）
- 八字合盘：单盘/合盘切换、甲乙双盘、合盘对照（日主/日支/年支/五行互补/天干五合）、Ember 合盘 payload
- 档案：我的页面存多人档案，全工具选择器（八字/紫微/印占/西占/合盘），云同步 people_profiles（需跑 migration 003），本机兜底
- 设计打磨：甲乙卡片、选择器次级化、对照表、档案卡片
- 生产 726a5fd：档案云同步+设计打磨
- 视觉修复：档案表单卡片化、取消编辑隐藏、禁用按钮对比度、四柱边框、合盘推荐问题
- Ember 朗读：speechSynthesis，每条回复播放/停止
- 首页漏斗：已做后按 Jinnie 要求回退，未上线
- 进行中：Ember 后端升级包（提示词/few-shot/精度标记/记忆可删/付费墙展示/输入折叠）
- Ember升级包：后端提示词重写（体系边界/结论分条追问/三组few-shot/精度降级/边界）、前端payload精度+锚点、记忆可删、付费墙展示、输入折叠；修meihua/bagua别名。后端需粘贴worker.js生效。
- Logo：Jinnie 选定渐变月牙，嵌 favicon + apple-touch-icon
