# 多站点引擎评估与交接

## 已验收基线
- 上游 v1.8.0: 88de6702858e4d7497622851ee4fbb059d715b75
- 预览提交 15ff18b12de15f932517ad3631d2be1cc7016367
- CI 52859642505 / Job 163637587011: success
- Artifact 18285896860: screenshots and route report.
- 免费 ubuntu runner；无生产部署、无付费 API。后台官方浏览器测试使用模拟响应，不能视为生产登录验收。

## 源码抽查与复用边界
| 文件 | 已确认 | 缺口 |
|---|---|---|
| scripts/create-impl.mjs | 目标目录脚手架、模块选择、plan、增量保护 | 非共享多站点运行时 |
| template/site.config.json | 单产品 SEO、主题、法务、分析配置 | 站点注册表及按域名路由 |
| modules/marketing/src/marketing/blog-store.ts | D1 Markdown CMS、8 locales、草稿/发布/归档、审计 | 任意页面及不可变版本、站点隔离 |
| modules/marketing/src/marketing/sitemap.ts | 静态和动态博客 sitemap | 按站点和发布快照生成 |
| template/src/admin/control-plane/mcp.ts | Bearer 鉴权、权限过滤、幂等、审批、JSON-RPC | 多站点建站工具及站点级授权；网页连接器兼容性待实测 |

以上为抽查，不是完整源码安全审计。哥飞模式为独立运行时管理内容，A7s 为生成独立产品；不把两者混为一谈。

## 建议研发路线（待确认独立引擎归属）
B01: 独立多站点运行时最小原型。站点、域名、页面、不可变草稿/发布快照，两个站点隔离，未知域名拒绝；默认关闭发布。
B02: 页面及素材 CMS，HTML/CSS/JS 安全隔离、路径规范化、上传限制、版本并发控制。
B03: MCP 读写工具，站点范围权限、幂等、审计；发布需要明确授权。
B04: SEO/GEO 检测、sitemap、robots、canonical、hreflang、真实截图、词频（不承诺排名）。
B05: 预览、原子发布、回滚及独立审计。
B06: A7s 作为收费 AI 产品模板适配器，保留其原生支付/积分/账户模块；纯内容站不强制使用商业底座。

B01 验收：免费 Runner 上创建 A/B 两站；同路径不同内容；草稿不泄漏；发布后访问新版本；回滚恢复旧版本；跨站写入拒绝；未知 Host 拒绝；输出 HTTP/测试证据。无真实域名、无云资源创建、无 main 合并。
当前仅文档提交，跳过重复预览 CI。下一阶段代码提交必须重新运行 CI。
