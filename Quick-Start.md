# 安装与快速上手

> 本页依据仓库提交 [cdd22ae](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/commit/cdd22ae29952e4b11005aa317cb18afc821baa06) 的[源文档](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/README.md)整理。Wiki 是版本快照，不自动随代码更新；升级前请对照仓库最新文档。

## 安装与启动

需要受支持的 Python（以 `pyproject.toml` 为准）和 `uv`。先按 [SnowLuma 接入说明](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/SnowLuma)安装并配置 OneBot v11；已有 NapCat 部署可继续使用其兼容接入。

```bash
git clone https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper.git
cd bilibili-qq-group-gatekeeper
uv sync --locked --no-dev
cp .env.example .env
cp .env.prod.example .env.prod
chmod 600 .env.prod
```

Windows 使用 `Copy-Item .env.example .env` 和 `Copy-Item .env.prod.example .env.prod`。编辑私有 `.env.prod`，填入真实地址、超级管理员和令牌。`.env` 的 `ENVIRONMENT=prod` 选择 `.env.prod`；进程环境拥有最高优先级。

最小基础设施示意：

```dotenv
SUPERUSERS=["123456789"]
ONEBOT_WS_URLS=["ws://127.0.0.1:3001/"]
ONEBOT_ACCESS_TOKEN=replace-with-your-private-token
HOST=127.0.0.1
PORT=1128
WEBUI_ENABLED=true
WEBUI_TOKEN=replace-with-a-long-random-private-token
```

`ONEBOT_WS_URLS` 填实际适配器的正向 WS 地址；SnowLuma 示例使用 `/`，保留自定义路径时须与其服务端 `path` 一致。使用反向 WS 时可置空列表，将 SnowLuma 或 NapCat 的客户端地址设为 `ws://应用地址:1128/onebot/v11/ws`，配相同令牌并携带账号 ID。外网访问需自行配置 HTTPS/WSS 反向代理及访问限制。

启动默认独立服务：

```bash
uv run --locked --no-dev python bot.py
# 等价入口：uv run --locked --no-dev python -m app.main
```

`GET /healthz` 仅反映进程启动及 OneBot 连接数量，不证明 B站凭证有效或审核动作成功。受支持部署为单进程、一个 Uvicorn worker；不要并行启动多个审核实例。

后台每 30 秒检查 QQ 在线状态；首次就绪及连接恢复后扫描 `get_group_system_msg(count=100)`，持续健康时也在上次成功扫描至少 60 秒后补扫，防止漏推送。根据实现身份解析 SnowLuma 数组或 NapCat 列表，仅处理已启用群；列表窗口有限，详见[审核恢复规则](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules#启动与重连补审)。SnowLuma v2.2.0 原版存在申请转换缺陷，新部署须先按[核查记录](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/snowluma-request-incident-20261030.md)准备已修复的私有镜像，不能仅凭连接健康验收。

### 首次业务配置

首次可导入已有有效环境/JSON/群 YAML/管道，具体优先级和嵌套路径见[配置迁移](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Configuration#首次导入的实际优先级)。没有旧配置时，通过控制台创建真实群和内嵌审核阶段，并提供 B站凭证；仓库占位群默认关闭。

SQL 当前修订建立后，修改旧 `groups.yaml`、`review_pipeline.yaml`、`plugin_state.json` 或 `GROUP_1_*` 不会更新业务规则。以后通过控制台/配置 API/授权命令保存，或导入标准 V3 YAML。默认导出会脱敏，不能用作跨机器凭证恢复文件。

WebUI、反向 WS 与 H5 共用一个 FastAPI 服务，不再另外启动旧 WebUI HTTP 线程。配置与令牌本地恢复见[管理控制台](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Admin-Console)，监听与部署见[部署文档](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Deployment)。

生产目录统一入口、当前版本辨认、SnowLuma 运维、QQ 登录数据挂载及历史 NapCat 回滚副本见[生产运维](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/blob/cdd22ae29952e4b11005aa317cb18afc821baa06/docs/operations-layout.md)。

QQ 接入推荐 SnowLuma；已有 NapCat 的配置、登录数据、群申请标识差异及切换验收见[SnowLuma 迁移](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/SnowLuma)。

SnowLuma 官方 Docker 在 Xvfb 虚拟显示环境中后台运行原生 QQ，noVNC 仅用于登录和排障，关闭浏览器不影响 bot。当前生产只读烟测与全量数据核对已通过；**重启后免登录仍未验收**，不能仅凭勾选“自动登录”或配置持久化卷判定恢复完成。

## 规则示例

```yaml
when: "bili_account && no_conflict && bili_level >= 2 && (follow || medal_level >= 5)"
on_true: [approve]
on_false: [reject]
on_unknown: [ignore, notify_admin]
```

等级比较读取原始数值；看不到资料为 I。裸 `medal` 使用群门槛；`medal >= 5` 与 `medal_level >= 5` 都比较完整目标集合的最高等级。关注/粉丝牌各有多个目标时满足任一位即可。完整语法、输入清洗、误填 QQ 与路由见[审核规则](https://github.com/wuhutakeoffyoo/bilibili-qq-group-gatekeeper/wiki/Review-Rules)。

## 私聊管理命令

只响应配置的管理员私聊，群聊和未授权用户不回复。英文大小写不敏感；昵称含空格时加引号。

| 命令 | 权限与用途 |
| --- | --- |
| `/help`、`/帮助` | 管理员；查看用法 |
| `/查看配置 [群号]` | 管理员；查看当前配置 |
| `/检查qq <QQ号>` | 管理员；统计、绑定和最近记录 |
| `/检查bili <群号> <UID或昵称>` | 管理员；只读模拟，不发审批、不写申请/绑定/退群 |
| `/解除绑定 <QQ号>` | 管理员；解绑，保留历史审计 |
| `/设置群 <群号> [参数 值 ...]` | 超级管理员；将指定字段写入 SQL |
| `/设置cookie <Cookie>` | 超级管理员；替换凭证，清除旧刷新配对 |
| `/获取cookie` | 超级管理员；可选 CookieCloud 同步 |
| `/登录二维码` | 超级管理员；管理员凭证扫码登录 |
| `/移除退群记录 <QQ号>` | 超级管理员；删除该 QQ 各群退群记录 |
| `/待确认审批` | 超级管理员；查看未知动作 |
| `/确认审批 <审计ID> <applied\|failed>` | 超级管理员；核对真实结果后恢复记录 |

`/设置群` 参数：`enable`、`required_qq_level`、`required_bili_level`、`target_uids`、`target_medal_uids`、`required_medal_level`、`reject_reason_with_leave_time`、`reject_reasons`、`custom_reject_uids`。例如：

```text
/设置群 123456789 required_qq_level 4 required_bili_level 2
/设置群 123456789 reject_reasons '{"qq_level":"本群设有等级门槛"}'
/设置群 123456789 custom_reject_uids '{"12345":"请联系管理员核实"}'
```

`custom_reject_uids` 整项替换本群名单，传入 `'{}'` 可清空；各参数全部校验成功后才保存。内嵌管道、所有权和巡检等完整策略通过管理界面/版本化配置维护。只创建群号不会生成审核管道。`/检查bili` 未提供 QQ，QQ 等级、退群和绑定条件为 I，不代表真实申请会得到相同结果。
