# ThingsBoard Edge 开发环境搭建手册

> 适用版本：ThingsBoard Edge 4.3.x（分支 `release-4.3-sae-main`）
>
> 操作系统：Windows 11
>
> 最后更新：2026-02-26

---

## 目录

1. [项目概述](#1-项目概述)
2. [前置条件](#2-前置条件)
3. [问题一：Yarn 继承 Maven 代理参数导致 ui-ngx 构建失败](#3-问题一yarn-继承-maven-代理参数导致-ui-ngx-构建失败)
4. [问题二：IDE 环境选择——从 VSCode 迁移到 IntelliJ IDEA](#4-问题二ide-环境选择从-vscode-迁移到-intellij-idea)
5. [完整构建验证](#5-完整构建验证)
6. [常用命令速查](#6-常用命令速查)

---

## 1. 项目概述

ThingsBoard Edge 是 ThingsBoard 开源物联网平台的边缘计算版本，负责在边缘侧处理和分析数据，并与 ThingsBoard Cloud 同步。项目采用 **Maven + Node.js** 构建体系：

- **Maven**：主构建工具，管理 Java 模块的编译、打包和依赖
- **Node.js + Yarn**：由 `frontend-maven-plugin`（版本 1.12.0）管理，负责前端 Angular UI（`ui-ngx/`）的构建

> **注意**：与 ThingsBoard CE 不同，Edge 版本不包含 `transport`、`edqs`、`monitoring` 等模块，也不使用 Gradle 构建 packaging 模块。

### 关键版本

| 组件 | 版本 |
|------|------|
| Java | 17+ |
| Maven | 3.x |
| Node.js（自动下载） | v22.18.0 |
| Yarn（自动下载） | v1.22.22 |
| Angular | 18.2.13 |

---

## 2. 前置条件

### 2.1 网络代理

本项目在公司内网开发，需要通过代理（`localhost:10808`）访问外部资源。涉及两处代理配置：

- **Maven 代理**：`~/.m2/settings.xml`
- **系统代理**：v2ray / clash 等工具监听 `localhost:10808`

### 2.2 必备软件

- JDK 17 或更高版本
- Maven 3.x
- IntelliJ IDEA（推荐 Ultimate 版）
- Git
- 代理工具（确保 `localhost:10808` 可用）

> **注意**：Node.js 和 Yarn 不需要手动安装，`frontend-maven-plugin` 会自动下载到各模块的 `target/` 目录中。

---

## 3. 问题一：Yarn 继承 Maven 代理参数导致 ui-ngx 构建失败

### 3.1 问题现象

执行 `mvn package` 构建 `ui-ngx` 模块时，Yarn 命令以退出码 1（exit code 1）失败。错误日志中可能出现类似以下内容：

```
error An unexpected error occurred: "https://registry.yarnpkg.com/...:
  self-signed certificate in certificate chain"
```

或者 Yarn 命令行参数中出现了不应该存在的代理参数。

### 3.2 根因分析

`frontend-maven-plugin` 在调用 Yarn 时，默认会将 Maven `settings.xml` 中配置的代理信息（`localhost:10808`）作为命令行参数传递给 Yarn。然而 Yarn 并不能正确处理这种方式传入的代理参数，导致命令执行失败。

具体流程：

1. Maven 读取 `~/.m2/settings.xml` 中的 `<proxies>` 配置
2. `frontend-maven-plugin` 检测到 Maven 代理设置
3. 插件将代理以参数形式附加到 Yarn 命令中
4. Yarn 不能正确解析这些参数 → **exit code 1**

### 3.3 解决方案

在 `ui-ngx/pom.xml` 的 `frontend-maven-plugin` 配置中，添加一行禁止 Yarn 继承 Maven 代理配置：

```xml
<plugin>
    <groupId>com.github.eirslett</groupId>
    <artifactId>frontend-maven-plugin</artifactId>
    <configuration>
        <installDirectory>target</installDirectory>
        <workingDirectory>${basedir}</workingDirectory>
        <!-- 关键修复：阻止 Maven 代理参数传递给 Yarn -->
        <yarnInheritsProxyConfigFromMaven>false</yarnInheritsProxyConfigFromMaven>
    </configuration>
    ...
</plugin>
```

**文件位置**：`ui-ngx/pom.xml` 第 51 行

此修改已提交至仓库：

```
commit 997f7e22 - Fix npm initiated yarn command included proxy param
                 result in exit code 1 and failing ui-ngx build
```

### 3.4 补充说明

- Yarn 自身的网络配置在 `ui-ngx/.yarnrc` 中，目前只设置了 `network-timeout 1000000`
- 如果 Yarn 自身需要代理，应通过环境变量 `HTTP_PROXY` / `HTTPS_PROXY` 或 `.yarnrc` 配置，而不是由 Maven 传递

---

## 4. 问题二：IDE 环境选择——从 VSCode 迁移到 IntelliJ IDEA

### 4.1 问题现象

使用 VSCode 进行 ThingsBoard Edge 开发时遇到多种问题：

- Java 语言服务（Language Server）对大型 Maven 多模块项目支持不够稳定
- Maven 构建集成不如原生 IDE 顺畅
- 调试、重构等高级功能体验较差
- 代码索引速度慢，频繁出现卡顿

### 4.2 解决方案：使用 IntelliJ IDEA

ThingsBoard Edge 作为大型 Java + Maven 多模块项目，IntelliJ IDEA 是更合适的 IDE 选择。

#### 步骤 1：克隆仓库

```bash
git clone -b release-4.3-sae-main https://github.com/MrXQ/thingsboard-edge.git --depth 1
```

> `--depth 1` 表示浅克隆，仅拉取最新一次提交，可大幅减少下载体积和时间。如需完整历史记录，去掉该参数即可。

#### 步骤 2：首次命令行构建

在用 IDEA 打开项目**之前**，先在命令行完成一次完整构建，确保所有依赖下载完毕且构建正常：

```bash
cd thingsboard-edge
mvn clean install -DskipTests
```

> **为什么先命令行构建？**
> - 确保 Maven 依赖、Node.js、Yarn 等全部下载到位
> - 如遇到问题一（Yarn 代理）中描述的错误，可先按前文方案修复
> - IDEA 导入时会直接复用已下载的依赖，索引速度更快、更稳定

#### 步骤 3：用 IDEA 导入项目

1. 打开 IntelliJ IDEA
2. 选择 **File → Open**
3. 选择项目根目录（如 `D:\M088516\Projects\thingsboard-edge`）
4. IDEA 会自动检测到 `pom.xml` 并提示作为 Maven 项目导入
5. 等待索引完成（首次可能需要较长时间）

#### 步骤 4：配置 JDK

1. **File → Project Structure → Project**
2. 设置 Project SDK 为 JDK 17 或更高版本
3. Project language level 设为 17

#### 步骤 5：配置 Maven（可选）

1. **File → Settings → Build, Execution, Deployment → Build Tools → Maven**
2. 确认 Maven home path 指向本地 Maven 安装路径
3. User settings file 指向 `C:\Users\<用户名>\.m2\settings.xml`（含代理配置）

#### 步骤 6：配置代理（可选）

如果 IDEA 自身需要访问外部资源（如插件市场）：

1. **File → Settings → Appearance & Behavior → System Settings → HTTP Proxy**
2. 选择 **Manual proxy configuration**
3. 填入 `localhost` / `10808`

### 4.3 IDEA 项目结构

导入后，IDEA 会识别以下关键模块：

```
thingsboard-edge (root)
├── netty-mqtt/          ← Netty MQTT broker 模块
├── common/              ← 公共模块（actor, cache, dao-api, data, edge-api, queue 等）
├── rule-engine/         ← 规则引擎
├── dao/                 ← 数据访问层
├── ui-ngx/              ← Angular 前端（可独立开发）
├── tools/               ← 构建辅助工具
├── application/         ← 主应用入口（Edge 服务端）
├── msa/                 ← 微服务架构
│   ├── tb-edge          ← Edge 单体 Docker 镜像
│   └── tb-edge-node     ← Edge 节点微服务 Docker 镜像
├── rest-client/         ← REST 客户端库
├── docker/              ← ThingsBoard 平台侧 Docker Compose 文件
└── docker-edge/         ← ThingsBoard Edge 侧 Docker Compose 文件
```

> **与 ThingsBoard CE 的区别**：Edge 版本没有 `transport/`（独立传输模块）、`edqs/`、`monitoring/`、`msa/tb-node`、`msa/js-executor`、`msa/web-ui` 等模块。

---

## 5. 完整构建验证

### 5.1 环境检查清单

在开始构建前，确认以下配置全部就位：

| 检查项 | 配置文件 | 关键内容 |
|--------|----------|----------|
| Maven 代理 | `~/.m2/settings.xml` | `<proxy>` 指向 `localhost:10808` |
| Yarn 代理隔离 | `ui-ngx/pom.xml` | `<yarnInheritsProxyConfigFromMaven>false</yarnInheritsProxyConfigFromMaven>` |
| JDK | 系统环境变量 | JDK 17+ 已安装且 `JAVA_HOME` 已设置 |

### 5.2 构建命令

```bash
# 完整构建（跳过测试，加快速度）
mvn clean install -DskipTests

# 仅构建前端
cd ui-ngx
mvn clean install -DskipTests

# 仅构建后端（跳过前端）
mvn clean install -DskipTests -pl !ui-ngx
```

### 5.3 常见构建失败排查

| 错误现象 | 可能原因 | 解决方法 |
|----------|----------|----------|
| Yarn exit code 1 | Maven 代理参数被传递给 Yarn | 参见 [问题一](#3-问题一yarn-继承-maven-代理参数导致-ui-ngx-构建失败) |
| `node` / `yarn` 命令未找到 | `frontend-maven-plugin` 未正确安装 | 删除 `ui-ngx/target/` 后重试 |
| OutOfMemoryError | 前端构建内存不足 | 设置 `MAVEN_OPTS=-Xmx4g` |

---

## 6. 常用命令速查

```bash
# 检查 Maven 代理配置
cat ~/.m2/settings.xml

# 查看 Node.js / Yarn 版本（由 frontend-maven-plugin 安装）
ui-ngx/target/node/node --version
ui-ngx/target/node/yarn/dist/bin/yarn --version

# 清理并重新构建
mvn clean install -DskipTests

# 仅启动前端开发服务器
cd ui-ngx && mvn compile -P yarn-start
```

---

## 附录：配置文件模板

### A. Maven 代理配置（`~/.m2/settings.xml`）

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <proxies>
    <proxy>
      <id>http-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>localhost</host>
      <port>10808</port>
    </proxy>
    <proxy>
      <id>https-proxy</id>
      <active>true</active>
      <protocol>https</protocol>
      <host>localhost</host>
      <port>10808</port>
    </proxy>
  </proxies>
</settings>
```
