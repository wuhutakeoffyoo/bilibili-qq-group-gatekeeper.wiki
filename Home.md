# Bilibili QQ Group Gatekeeper 中文 Wiki

通过 B站账号资料审核 QQ 入群申请的独立服务，面向部署者、管理员和开发者。

当前 V3 默认采用 **FastAPI + 独立 OneBot v11 WebSocket**，默认运行不依赖 NoneBot2；支持 SnowLuma 与 NapCat，以 SQLite v4 保存业务数据及配置。受支持部署为**单进程、单 Uvicorn worker**。

## 按任务阅读

| 任务 | 文档 |
| --- | --- |
| 首次安装、启动及私聊命令 | [快速安装与启动](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Quick-Start) |
| 理解SQL配置、迁移与版本回滚 | [配置、迁移与历史](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Configuration) |
| 理解T/F/I、输入分流和pending | [审核规则与恢复](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules) |
| 解释拒绝原因和修正方式 | [拒绝反馈](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Rejection-Feedback) |
| 配置Cookie、扫码和刷新 | [B站凭证管理](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Credentials) |
| 使用管理界面、API与本地恢复 | [管理控制台与API](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Admin-Console) |
| 部署systemd、备份与升级 | [部署、升级与备份](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Deployment) |
| 接入QQ、处理适配器迁移 | [SnowLuma接入与迁移](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/SnowLuma) |
| 启用可选挑战、H5与入群后复查 | [所有权验证与巡检](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Ownership-and-Patrol) |
| 了解模块边界和运行机制 | [系统架构](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Architecture) |
| 配置邮件通知和磁盘监测 | [邮件与磁盘告警](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Alerts) |
| 区分已实现、已测试及未验收能力 | [功能状态与验收边界](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Validation-Boundaries) |
| 排查常见使用问题 | [常见问题](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/FAQ) |

## 上线前必须知道

1. **健康端口不是业务验收。** /healthz 仅反映进程启动及 OneBot 连接数量，不证明 B站凭证有效或真实审批成功。
2. **SnowLuma v2.2.0 原版存在申请转换缺陷。** 新部署请先依据[申请漏收核查记录](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/snowluma-request-incident-20261030.md)准备已修复的私有镜像。
3. **未验收不等于不可用，也不等于已通过。** 按现有记录，SnowLuma 重启后免登录及同意/拒绝真实新申请仍未完成验收；只读烟测和测试夹具不能代替真实受控验证。
4. **pending 不能靠猜测消除或直接重试。** 动作结果未知时应核对精确证据，再通过管理员确认恢复，见[审核规则](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。
5. **绑定不是所有权证明，粉丝牌不是当前舰长。** 看不到的资料保留为 I（未知），不要当作 F（不满足）。
6. **注意外部写操作。** 启动、凭证或目标修改可能触发 B站自动关注；真实审批、关注、刷新确认、评论删除及踢人等应单独受控验收，不属于只读烟测。
7. **保护秘密及申请者隐私。** Cookie、Token、SQLite 数据库、登录数据和备份不能上传公开仓库；脱敏配置导出不等于可恢复凭证的备份。

## 版本与维护

本 Wiki 是依据仓库提交 [cdd22ae29952e4b11005aa317cb18afc821baa06](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/commit/cdd22ae29952e4b11005aa317cb18afc821baa06)整理的文档快照，不会自动随代码更新。代码升级后应重新核对对应行为及下列源文档。历史生产记录描述其当时的状态，不能推断当前部署已完成验收。

- [仓库最新文档目录](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/main/docs/README.md)
- [2026-10-26 生产基线](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/production-acceptance-20261026.md)
- [2026-10-30 申请漏收核查](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/snowluma-request-incident-20261030.md)
- [V3 实施与验收](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/v3-implementation.md)
- [贡献指南](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/CONTRIBUTING.md) · [更新日志](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/main/CHANGELOG.md)
- [反馈问题](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/issues)
