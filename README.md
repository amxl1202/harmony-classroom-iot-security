# ClassGuard · 智能教室物联网安防系统

> Java 后端 | Spring Boot · MyBatis · MQTT · JWT

ClassGuard 面向校园教室安防场景，利用 RK2206 设备感知环境变化与执行控制，通过 MQTT 实时上报和下发指令，由鸿蒙 APP 提供远程管理、告警处置及历史查询。

| 项目组件 | 技术与入口 |
| --- | --- |
| Java 后端 | 本仓库 |
| 鸿蒙 APP | [ClassGuard Harmony](https://github.com/amxl1202/harmony-classroom-iot-security-app) |
| 物联网设备 | RK2206 · OpenHarmony LiteOS-M · C |
| 消息与存储 | EMQX · MQTT 3.1.1 · MySQL |

## 系统架构

```mermaid
flowchart TD
    APP["鸿蒙 APP · ArkTS / ArkUI"]
    API["Java 后端 · Spring Boot"]
    MQTT["EMQX · MQTT Broker"]
    DEV["RK2206 · 传感器与执行器"]
    DB[("MySQL")]

    APP <-->|REST / JWT| API
    APP <-->|MQTT over WebSocket| MQTT
    API <-->|MQTT| MQTT
    DEV <-->|MQTT| MQTT
    API <--> DB
```

## 主要功能

- 用户登录、JWT 鉴权、BCrypt 口令哈希、管理员邀请码管理。
- 订阅设备状态、告警与指令回执，支持状态更新、告警去重及历史记录。
- REST 远程控制接口统一校验管理员权限，通过 MQTT QoS 1 下发指令及等待设备回执。
- MyBatis 数据访问、统一响应与错误码、启动依赖自检。

## 技术栈

| 层级 | 技术 |
| --- | --- |
| 运行时 | Java 17、Spring Boot 3.0.2 |
| 持久层 | MyBatis 3.0、MySQL 8.0 |
| 消息通信 | Eclipse Paho 1.2.5、EMQX 5.3、MQTT 3.1.1 |
| 认证 | JWT（jjwt 0.11.5）、BCrypt |
| 测试 | JUnit 5、Mockito |

## 核心设计（当前公开版本）

### 远程指令与异步回执

```mermaid
sequenceDiagram
    participant A as APP
    participant B as Java 后端
    participant M as EMQX
    participant D as 设备
    A->>B: POST /api/devices/{deviceId}/command
    B->>B: 权限校验、登记 CompletableFuture
    B->>M: 发布 cmd（QoS 1）
    M->>D: 指令下发
    D->>M: cmd_resp（QoS 1）
    M->>B: 关联 cmd_id、处理执行回执
    B-->>A: 执行结果或 3002 超时
```

先注册等待对象再发布指令，可以避免回执早于 Future 注册所产生的时序问题。当前版本等待回执 3 秒，超时后保留下发上下文 5 分钟，供迟到回执补录。

### 告警去重

设备端告警编号由上电计数生成，重启后可能重复。当前版本采用 `(alarm_id, created_at)` 联合唯一索引与 10 秒去重窗口，避免短时间重复上报。

### MQTT 接收与处理

MQTT 接收回调将报文投递到有界执行队列，单线程进行业务处理。在队列拥塞、异常或进程退出场景下仍存在可靠性边界，整合版对此做了进一步改进。

## 快速开始（当前公开版本）

环境要求 Java 17、Maven、MySQL 8.0 与 EMQX 5.3。

1. 使用原项目配套的 `classroom_security_init.sql` 初始化数据库，使用 `classroom_security_user.sql` 配置业务账号。完整初始化脚本位于原实习交付资料中，当前公开仓库的 `sql/` 保存 V0.5 告警升级脚本。
2. 将 `application-local.properties.example` 复制为 `application-local.properties`，填写 MySQL、MQTT 凭据及 JWT 随机密钥。也可通过 `CLASSROOM_DB_PASSWORD`、`CLASSROOM_MQTT_PASSWORD` 和 `CLASSROOM_JWT_SECRET` 注入。
3. 启动 EMQX 并检查实际 TCP 监听端口（项目默认 11883），随后执行：

```bash
mvn spring-boot:run
```

等待启动自检完成后，打开鸿蒙 APP 进行联调。

```bash
mvn test
```

测试 profile 关闭外部依赖启动自检，以便独立运行单元测试。

## 通信契约

REST 使用 `{"code":0,"message":"success","data":...}` 统一响应格式。常用错误码为 1001 参数错误、1005 邀请码无效、2001 登录凭证失效、2003 无权限、3002 设备指令超时。

MQTT 主题以 `classroom/{cid}/device/{did}/` 为前缀。

| 主题后缀 | 方向 | 设计 QoS |
| --- | --- | --- |
| data | 设备 → APP / 后端 | 0 |
| status | 设备 → APP / 后端 | 1（Retain、LWT） |
| alarm | 设备 → APP / 后端 | 1 |
| cmd | 后端 → 设备 | 1 |
| cmd_resp | 设备 → APP / 后端 | 1 |

## 目录结构

```text
src/main/java/com/example/classguard/
├── config/       JWT 拦截、MQTT 配置、启动自检
├── controller/   REST 接口
├── service/      业务逻辑与 MQTT 消息处理
├── mapper/       MyBatis 数据访问
├── entity/ dto/  数据实体与接口模型
└── exception/    业务错误与全局异常
sql/             数据库版本迁移
src/test/        自动化测试
```

## V0.6 整合改进进度

已在本地完成统一工程整合和隔离环境验证。以下是整合版的改进记录，当前公开仓库仍为原后端版本。

| 改进项 | V0.6 结果 |
| --- | --- |
| 工程组织 | 后端、鸿蒙、固件、数据库、部署与文档进入统一工程 |
| 指令可靠性 | 随机指令 ID、数据库持久化下发上下文、重启后迟到回执补录 |
| 消息处理 | 关键 MQTT 消息处理完成后确认、回执来源校验、设备范围告警去重 |
| 安全与部署 | 凭据外置、EMQX 最小权限 ACL、Docker Compose 与本机 JAR 备用部署 |
| 自动化测试 | 22 项后端测试全部通过（原 15 项，新增 7 项） |

在本地真实 MySQL 8.0.43、EMQX 5.3.2、本机 Java 后端及软件模拟设备环境中，已验证 5/5 次指令往返、重复回执、3002 超时后补录、告警去重及后端重启后离线回执恢复。该验证采用软件模拟设备；完整 Java 镜像构建受本机镜像源限制，RK2206 真机编译、烧录及完整硬件验收仍待补充。

## 安全与项目说明

本项目源于多人生产实习合作。公开仓库中的配置和脚本仅适用于受控演示环境，部署时使用独立随机凭据、独立 MQTT 用户及最小权限数据库账户。对于历史公开凭据，部署方应实际轮换，避免重复使用。请勿将真实密码、JWT 密钥与本地配置提交到版本库。


