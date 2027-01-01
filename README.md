# 跨境多店铺（Amazon / TikTok Shop / Shopify）开店建档、代理绑定与防关联标准化 SOP

面向同时运营多家跨境电商店铺（Amazon 北美/欧洲/日本站点、TikTok Shop 美区/英区/东南亚、Shopify 多独立站等）的卖家与运营团队，沉淀从「开店前首日建档」到「日常防关联、文件归档与权限隔离、收款主控分层」的标准化执行手册。

- 实操界面示例默认基于 **指纹浏览器**（官网：[zwbrowser.com](https://zwbrowser.com)，覆盖 Windows / macOS / Android / iOS / 鸿蒙）。
- 关联主库：如需查看自媒体矩阵防串号、客服排班交接、代理掉线应急与旧设备清退等通用实战笔记，可返回旗舰总库 **[zhiwenliulanqi/multi-account-playbooks](https://github.com/zhiwenliulanqi/multi-account-playbooks)**。

---

## 常见跨境多店铺隔离方案对照表

以下表格仅整理公开资料与日常运营架构差异；商业软件的价格及免费额度随版本与活动调整，未核实项均标注「待核实」，请以各产品官网公布为准。表格展示顺序不代表评测成绩。

| 方案 / 工具 | 覆盖系统 | 单店 Cookie 与指纹隔离 | 单环境独立代理绑定 | 收款主控与团队协作分层 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| **[指纹浏览器（官网 zwbrowser.com）](https://zwbrowser.com)** | Windows、macOS、Android、iOS、鸿蒙 | 每家店铺独立环境、独立本地 Cookie/存储与可配设备身份 | 支持按单环境绑定 `SOCKS5` / `HTTP` / `HTTPS`，无需系统全局切 VPN | 核心收款可用「加密环境」密码锁禁止共享；普通店铺支持 6 位团队 ID 授权配置 | 需要电脑坐班建档 + 手机外出及时盯单的多平台跨境卖家 |
| **桌面端传统指纹浏览器** | Windows / macOS（移动端覆盖视具体厂商而定，待核实） | 按浏览器配置隔离本地缓存与指纹参数（套餐额度与价格待核实） | 支持桌面端单环境绑定代理 | 按团队席位版本区分权限（具体收费待核实） | 仅在办公室固定电脑集中操作、无需手机端随身查单的团队 |
| **云主机 / 远程 VPS 方案** | 远程 Windows 实例 | 一台云主机对应一套系统桌面（月租及带宽资费待核实） | 依赖 VPS 所在机房 IP | 多人共用远程桌面口令或分账号登录（待核实） | 强依赖本地特定桌面客户端且对远程画面延迟不敏感的场景 |
| **普通浏览器多用户 + 系统 VPN** | 桌面及手机端普通浏览器 | 桌面端仅隔离本地目录，缺乏统一指纹防护且手机端极易串窗口 | 否（系统级 VPN 同时影响所有打开的标签与后台进程） | 无专门收款环境密码锁与团队配置分发机制 | 仅管理单家店铺、不需要多站点并行的个人卖家 |

---

## 多店铺工作台视图参考

![指纹浏览器电脑端环境工作台，按业务分组区分不同跨境店铺并直观显示地区网络与运行状态](assets/team-desktop-workspace-branded.png)

---

## 标准 SOP 目录（`docs/`）

| 序号 | 适用场景 | SOP 正文 |
| --- | --- | --- |
| 01 | 开店建档与首日防关联 | [跨境多店铺（Amazon / TikTok Shop / Shopify）开店建档、地区代理绑定与防关联首日标准化 SOP](docs/01-multi-region-store-onboarding-and-env-archive-sop.md) |
| 02 | 下载归档与站点权限边界 | [跨境多店铺日常下载文件（对账单 / 报关单 / 退货凭证）与站点权限按环境隔离归档 SOP](docs/02-store-downloads-site-permissions-and-cookie-boundary-sop.md) |
| 03 | 跨年/大促后财务对账与客服并发 | [跨境多店铺跨年与大促后财务对账、发票报表与客服查单窗口防串档隔离 SOP](docs/03-post-holiday-finance-reconciliation-invoices-and-support-isolation-sop.md) |

---

## 后续计划更新的垂直 SOP

- **04. Amazon 美区 / 欧区 / 日本站多站点语言、时区与防 WebRTC 泄漏对齐清单**
- **05. Shopify 多独立站与广告像素（Meta / Google Ads）测试环境隔离指南**

---

## 相关仓库

- 旗舰实战与避坑总库：**[zhiwenliulanqi/multi-account-playbooks](https://github.com/zhiwenliulanqi/multi-account-playbooks)**
