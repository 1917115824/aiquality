---
name: aiquality-oracle
description: 诊断和修复 AIQuality 的 Oracle 客户端加载、连接配置与结构变更问题。遇到 DPI-1047、ORA-12505 或数据库配置时读取。
---

# AIQuality Oracle

处理连接配置或客户端加载前读取 `server/ORACLE.md`。不要把数据库地址、用户名、密码写入仓库文件、issue、命令输出或报告。

## 诊断

- 在仓库根目录运行 `pnpm --filter server check:oracle`；它只读取 `server/.env`、打印平台/客户端信息并尝试加载客户端，不连库、不输出密码。
- `DPI-1047` 是本地 Oracle Client 加载失败，不是密码或 AI 模型问题。检查 Node 与 Instant Client 位数、`ORACLE_MODE`、`ORACLE_CLIENT_LIB_DIR`（相对 `server/`）、`oci.dll`、VC++ 运行库及平台一致性。
- Thick 是默认兼容模式；Thin 忽略客户端目录且要求 Oracle 12.1+，不会在 Thick 失败时自动回退。
- `ORA-12505` 通常是 SID/服务名不匹配。`DB_SERVICE_NAME` 优先于 `DB_SID`；按管理员给的值只启用一个，然后重启 NestJS。
- 已有库和生产环境保持 `DB_SYNCHRONIZE=false`；TypeORM 自动同步可能改写现有结构并触发 `ORA-02260`。结构变更走审核过的 SQL migration。

## 验证

- 配置变更后重启服务，重新运行 `pnpm --filter server check:oracle` 和 `node --test server/test/oracle-options.test.cjs`。
- 确认运行时实际加载的是目标 `server/.env`，但不要打印其中的密钥。
