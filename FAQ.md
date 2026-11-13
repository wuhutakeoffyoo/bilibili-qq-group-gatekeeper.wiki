# 常见问题

> 本页依据仓库提交 [cdd22ae](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/commit/cdd22ae29952e4b11005aa317cb18afc821baa06)及对应源文档整理；Wiki 是版本快照，升级前请对照最新文档。

## 为什么修改 groups.yaml 不生效？

首次导入并建立 SQL 当前修订后，业务规则以 SQLite 为准。应使用管理控制台、配置 API 或授权命令保存；旧 YAML/JSON 和群环境变量不再覆盖 SQL。见[配置与迁移](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Configuration)。

## 为什么修改环境文件的 WebUI Token 无效？

SQL 建立后，WebUI 开关、Token 和安全字段由 SQL 管理，环境文件不会覆盖现有修订。按[管理控制台的本地恢复说明](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Admin-Console)操作，并保持回环地址监听，避免将管理端直接暴露到公网。

## OneBot 已连接，为什么没有审核申请？

连接成功不表示 QQ 已在线或审批可用。依次核对 QQ 身份与在线状态、目标群启用状态、内嵌审核管道、适配器能力、启动/重连及周期补扫记录与审计。SnowLuma 的请求转换问题和有限列表窗口也需检查。见[SnowLuma接入](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/SnowLuma)与[审核规则](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。

## /检查bili 的模拟通过，是否代表真实申请会通过？

不是。该命令是只读模拟，不执行审批、不写申请或绑定。没有申请 QQ 时，QQ 等级、退群和绑定相关条件为 I；真实申请的输入与上下文不同。见[审核规则与模拟验收](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。

## pending 是失败还是成功？可以直接重试吗？

都不能据此断定。pending 表示动作尚待确认，直接重复操作可能产生错误结果。核对请求和真实外部结果的精确证据后，由授权管理员确认 applied 或 failed。见[审核规则与恢复](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。

## I 与 F 有何不同？ignore 又是什么？

T 表示满足，F 表示不满足，I 表示资料未知或无法确定。未知不应伪装成不满足；ignore 是规则分支中的动作，不是第四种条件值。见[审核规则](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。

## 有粉丝牌就等于当前舰长吗？

不是。粉丝牌条件不能证明当前舰长资格，账号绑定也不能证明账号归申请者所有。外部资料可见性仍会限制判断。见[功能状态与验收边界](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Validation-Boundaries)及[所有权验证](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Ownership-and-Patrol)。

## 备份配置就足够了吗？配置回滚等于软件回退吗？

不够，也不等同。需按部署文档进行 SQLite 一致性备份，同时保护完整 data/、实际环境文件和服务配置。脱敏导出不能恢复凭证；配置回滚是追加修订，软件回退还必须考虑数据库版本兼容，旧 schema3 程序不能读取 v4 库。见[部署与备份](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Deployment)及[配置与迁移](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Configuration)。

## 关闭 noVNC 浏览器会停止 QQ 吗？

SnowLuma 官方 Docker 在 Xvfb 虚拟显示中后台运行原生 QQ，noVNC 主要用于登录和排障，关闭浏览器不会停止后台 QQ。但重启后免登录仍需要实际验收，不能仅凭自动登录选项或挂载卷判断成功。见[SnowLuma接入](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/SnowLuma)。

## 提交 Issue 应提供哪些信息？

提供版本或提交号、复现步骤、预期与实际结果及脱敏日志，并说明是模拟、只读接口还是实际外部动作。不要公开 Cookie、Token、SQLite、登录数据、备份或申请者隐私。参阅[贡献指南](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/CONTRIBUTING.md)，在[Issues](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/issues)反馈。
