# 谷歌投放跟踪看板 · GitHub Pages 静态站点

本目录是一套**自包含静态站点**，可直接上传 GitHub 仓库并通过 GitHub Pages 在线访问。所有 HTML 无外部资源依赖（图表为内嵌 SVG，样式与脚本均内联），无需构建。

## 文件说明

| 文件 | 用途 |
|---|---|
| `index.html` | 主看板（CEO 版）入口：结论 → 日均消耗与效率明细 → 近30天三指标折线图 → 谷歌媒体日均消耗结构变化 → 数据校验链接 |
| `verification.html` | 纯数据校验版：25 项指标、7 日逐日明细、算术对比、极值、收入结构、CSV 导出 |
| `report.md` | 主看板 Markdown 简报版 |
| `verification.md` | 数据校验版 Markdown |
| `tax.html` | 任务二「税后回传数据监控」看板：TT/Meta 税后渠道 vs 大盘对比 |
| `tax.md` | 任务二看板 Markdown 正文 |
| `.nojekyll` | 禁用 Jekyll 处理，确保 Pages 原样发布 |

数据截止 2026-11-30 完整日，报告日期 2026-12-01。

## 上线步骤

1. 新建 GitHub 仓库（建议 Public，Private 需 GitHub Pro 才能用 Pages）。
2. 把本目录**全部文件**（含隐藏文件 `.nojekyll`）上传到仓库根目录。
3. 仓库 → Settings → Pages → Build and deployment：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main` / `/ (root)` → Save
4. 等待部署完成，访问 `https://<用户名>.github.io/<仓库名>/`。

## 本地预览

在本目录执行 `python -m http.server 8000`，浏览器打开 `http://localhost:8000/`。
不建议直接双击 `index.html`：部分浏览器对 `file://` 下的内联脚本与下载行为有限制。

## 更新数据

站点文件由项目根目录 `out/build_ceo_report.py` 与 `out/build_data_report.py` 生成后复制而来。每日定时任务会更新 `out/` 下的原始 HTML/MD；如需同步到 Pages，把新生成的两份 HTML/MD 按上表文件名覆盖到本目录再提交即可。

## 口径

- 金额按系统原值、零时区、未做币种换算。
- 近30天为单张 SVG 双折线（日消耗左轴、综合达标率右轴），图例可点击隐藏/恢复，保留 H5 / ios直投切换。
- 结构变化按 H5业务 / NS-app-IAP业务 / NS-app-IAA业务 三类拆分（businessType 收费/免费），与 ios直投渠道号口径不同，不可混用。
- 页面只展示系统返回数据及其直接计算的均值、差值、极值与占比，不含任何判断或建议。

## 任务二：税后回传数据监控

- 在线看板：[tax.html](tax.html)（免登录，随每日 19:35 定时任务更新）
- 筛选口径：链路 = 直投 + W2A + 无落地页W2A；业务类型 = 收费；TikTok 税后渠道 `NATTUAAACJ` / Meta 税后渠道 `NAFBUAAACS`（包含渠道）对比大盘（不包含渠道）。
- 内容：TT / Meta 两组税后 vs 大盘在完整日、近 7 日、前 7 日的消耗、D0 ROI、综合达标率与差值，附综合达标率逐日走势和逐日明细。
- 与任务一（Google / H5 / ios直投）口径不同，不可混用。
