# 入门指南

> **相关源文件**
> * [.gitignore](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/.gitignore)
> * [Makefile](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile)
> * [README.md](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/README.md)
> * [doc/hardware_manager.md](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/doc/hardware_manager.md)
> * [src/chassis/power_controler.cc](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/chassis/power_controler.cc)
> * [xmake.lua](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua)

本文档提供了在不同机器人平台上构建、配置和部署GKD_Control机器人控制系统的说明。它涵盖了多构建系统支持、特定机器人配置和竞赛机器人的部署程序。

有关核心架构和控制系统的详细信息，请参阅[核心架构](wiki/Core-Architecture)。有关硬件特定控制实现的信息，请参阅[硬件控制系统](wiki/Hardware-Control-Systems)。

## 先决条件

GKD_Control系统在构建前需要几个依赖项和系统配置：

| 依赖项 | 用途 | 安装 |
| --- | --- | --- |
| `libserial` | 串行通信 | 通过构建系统自动构建 |
| `CAN utilities` | CAN总线接口 | 系统包管理器 |
| `pthread` | 多线程支持 | 标准C++库 |

### 系统接口设置

系统需要配置特定的硬件接口：

```mermaid
flowchart TD

CAN0["can0<br>底盘电机<br>比特率: 1000000"]
CAN1["can1<br>云台电机<br>比特率: 1000000"]
ACM0["/dev/ttyACM0<br>遥控器<br>权限: 777"]
SETUP_CAN0["sudo ip link set can0 up type can bitrate 1000000"]
SETUP_CAN1["sudo ip link set can1 up type can bitrate 1000000"]
SETUP_ACM0["sudo chmod -R 777 /dev/ttyACM0"]

SETUP_CAN0 --> CAN0
SETUP_CAN1 --> CAN1
SETUP_ACM0 --> ACM0

subgraph subGraph1 ["设置命令"]
    SETUP_CAN0
    SETUP_CAN1
    SETUP_ACM0
end

subgraph subGraph0 ["硬件接口"]
    CAN0
    CAN1
    ACM0
end
```

来源：[Makefile L60-L65](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile#L60-L65)

## 构建系统架构

GKD_Control系统支持三种具有相同功能的构建系统：

### 构建系统比较

| 构建系统 | 配置 | 目标选择 | 并行构建 |
| --- | --- | --- | --- |
| **GNU Make** | `Makefile` | `make sentry/hero/infantry` | `-j8` |
| **XMake** | `xmake.lua` | `xmake -f --type=<type>` | 自动并行 |
| **CMake** | `CMakeLists.txt` | 标准CMake工作流 | `make -j8` |

### 配置预处理器流程

```mermaid
flowchart TD

MAKE_SENTRY["make sentry"]
MAKE_HERO["make hero"]
MAKE_INFANTRY["make infantry"]
XMAKE_CONFIG["xmake -f --type=sentry"]
CONFIG_SENTRY["CONFIG_SENTRY=1"]
CONFIG_HERO["CONFIG_HERO=1"]
CONFIG_INFANTRY["CONFIG_INFANTRY=1"]
CONF_SENTRY["config_sentry.hpp"]
CONF_HERO["config_hero.hpp"]
CONF_INFANTRY["config_infantry.hpp"]
RX78_2["rx78-2"]
SENTRY_BIN["sentry"]
HERO_BIN["hero"]
INFANTRY_BIN["infantry"]

MAKE_SENTRY --> CONFIG_SENTRY
MAKE_HERO --> CONFIG_HERO
MAKE_INFANTRY --> CONFIG_INFANTRY
XMAKE_CONFIG --> CONFIG_SENTRY
CONFIG_SENTRY --> CONF_SENTRY
CONFIG_HERO --> CONF_HERO
CONFIG_INFANTRY --> CONF_INFANTRY
CONF_SENTRY --> RX78_2
CONF_HERO --> RX78_2
CONF_INFANTRY --> RX78_2

subgraph subGraph3 ["二进制输出"]
    RX78_2
    SENTRY_BIN
    HERO_BIN
    INFANTRY_BIN
    RX78_2 --> SENTRY_BIN
    RX78_2 --> HERO_BIN
    RX78_2 --> INFANTRY_BIN
end

subgraph subGraph2 ["配置头文件"]
    CONF_SENTRY
    CONF_HERO
    CONF_INFANTRY
end

subgraph subGraph1 ["预处理器宏"]
    CONFIG_SENTRY
    CONFIG_HERO
    CONFIG_INFANTRY
end

subgraph subGraph0 ["构建目标"]
    MAKE_SENTRY
    MAKE_HERO
    MAKE_INFANTRY
    XMAKE_CONFIG
end
```

来源：[Makefile L45-L52](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile#L45-L52)

 [xmake.lua L4-L12](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua#L4-L12)

## 机器人配置系统

系统使用编译时配置来支持单一代码库的多种机器人类型：

### 机器人类型规格

| 机器人类型 | IP地址 | 配置 | 主要特点 |
| --- | --- | --- | --- |
| **哨兵** | `192.168.1.211` | `CONFIG_SENTRY` | 双云台、多CAN、专用PID |
| **英雄** | `192.168.1.10` | `CONFIG_HERO` | 单云台、英雄电机、高功率 |
| **步兵** | `192.168.1.203` | `CONFIG_INFANTRY` | 标准配置、步兵电机、平衡设置 |

### 配置头文件选择

预处理器宏决定包含哪个配置头文件：

```mermaid
flowchart TD

BUILD_CMD["构建命令<br>make sentry/hero/infantry"]
MACRO_DEF["预处理器宏<br>-DCONFIG_SENTRY=1"]
IFDEF_SENTRY["#ifdef CONFIG_SENTRY"]
IFDEF_HERO["#ifdef CONFIG_HERO"]
IFDEF_INFANTRY["#ifdef CONFIG_INFANTRY"]
SENTRY_HPP["config_sentry.hpp<br>双云台设置"]
HERO_HPP["config_hero.hpp<br>英雄电机配置"]
INFANTRY_HPP["config_infantry.hpp<br>标准配置"]

BUILD_CMD --> MACRO_DEF
MACRO_DEF --> IFDEF_SENTRY
MACRO_DEF --> IFDEF_HERO
MACRO_DEF --> IFDEF_INFANTRY
IFDEF_SENTRY --> SENTRY_HPP
IFDEF_HERO --> HERO_HPP
IFDEF_INFANTRY --> INFANTRY_HPP

subgraph subGraph3 ["配置文件"]
    SENTRY_HPP
    HERO_HPP
    INFANTRY_HPP
end

subgraph subGraph2 ["头文件选择逻辑"]
    IFDEF_SENTRY
    IFDEF_HERO
    IFDEF_INFANTRY
end

subgraph subGraph1 ["宏定义"]
    MACRO_DEF
end

subgraph subGraph0 ["构建时选择"]
    BUILD_CMD
end
```

来源：[Makefile L45-L52](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile#L45-L52)

 [xmake.lua L9-L11](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua#L9-L11)

## 构建过程

### 使用GNU Make

```markdown
# 安装依赖项
make os-deps

# 为特定机器人类型构建
make sentry -j8    # 哨兵机器人
make hero -j8      # 英雄机器人  
make infantry -j8  # 步兵机器人

# 本地运行
make run
```

### 使用XMake

```markdown
# 配置构建类型
xmake -f --type=sentry --mode=debug

# 构建项目
xmake build

# 输出位置: build/[platform]/[arch]/[mode]/
```

### 构建依赖项

构建过程自动处理第三方库编译：

```mermaid
flowchart TD

SRC_CC["src/.ccsrc/**/.cc"]
INCLUDES["include/**/*.hpp"]
SERIAL_SRC["3rdparty/src-serial"]
SERIAL_LIB["3rdparty/lib/libserial.a"]
COMPILE_SERIAL["make -C serial"]
COMPILE_OBJ["g++ -c $(CPPFLAGS)"]
LINK_BINARY["g++ -o rx78-2 $(LDFLAGS)"]
RX78_2_BIN["build/rx78-2"]

SERIAL_SRC --> COMPILE_SERIAL
COMPILE_SERIAL --> SERIAL_LIB
SRC_CC --> COMPILE_OBJ
INCLUDES --> COMPILE_OBJ
SERIAL_LIB --> LINK_BINARY
LINK_BINARY --> RX78_2_BIN

subgraph Output ["输出"]
    RX78_2_BIN
end

subgraph subGraph2 ["构建过程"]
    COMPILE_SERIAL
    COMPILE_OBJ
    LINK_BINARY
    COMPILE_OBJ --> LINK_BINARY
end

subgraph subGraph1 ["第三方库"]
    SERIAL_SRC
    SERIAL_LIB
end

subgraph subGraph0 ["源文件"]
    SRC_CC
    INCLUDES
end
```

来源：[Makefile L88-L95](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile#L88-L95)

 [Makefile L93-L100](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/Makefile#L93-L100)

## 部署过程

系统包括每种机器人类型的自动部署脚本：

### 部署目标和命令

| 目标 | 命令 | 目的地 | 过程 |
| --- | --- | --- | --- |
| **哨兵** | `make to-sentry` | `gkd@192.168.1.211:/home/gkd/dev` | Docker构建 + SCP |
| **英雄** | `make to-hero` | `fish@192.168.1.10:/home/fish/dev` | Docker构建 + SCP |
| **步兵** | `make to-infantry` | `gkd@192.168.1.203:/home/gkd/dev` | Docker构建 + SCP |

### 部署工作流

```mermaid
flowchart TD

DEV_MACHINE["开发机器<br>Docker容器ID: 9d33ed2d8c3c"]
DOCKER_BUILD["sudo docker exec --workdir /home/zzsunil/dev/cpp/GKD_Control<br>9d33ed2d8c3c make [robot_type] -j8"]
SCP_SENTRY["sshpass -p 1 scp build/rx78-2<br>Unsupported markdown: link:/home/gkd/dev"]
SCP_HERO["sshpass -p 1 scp build/rx78-2<br>Unsupported markdown: link:/home/fish/dev"]
SCP_INFANTRY["sshpass -p 1 scp build/rx78-2<br>Unsupported markdown: link:/home/gkd/dev"]
SENTRY_ROBOT["哨兵机器人<br>192.168.1.211"]
HERO_ROBOT["英雄机器人<br>192.168.1.10"]
INFANTRY_ROBOT["步兵机器人<br>192.168.1.203"]

DEV_MACHINE --> DOCKER_BUILD
DOCKER_BUILD --> SCP_SENTRY
