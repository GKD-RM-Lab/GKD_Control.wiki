# 概述

> **相关源文件**
> * [.gitignore](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/.gitignore)
> * [CMakeLists.txt](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/CMakeLists.txt)
> * [README.md](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/README.md)
> * [doc/hardware_manager.md](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/doc/hardware_manager.md)
> * [include/robot_controller.hpp](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp)
> * [xmake.lua](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua)

## 目的和范围

GKD_Control是一个为竞技机器人平台设计的集成电气控制系统，特别针对DJI机甲大师（RoboMaster）竞赛机器人。该系统提供了对硬件子系统的集中协调，包括底盘移动、云台瞄准、射击机构和跨多种机器人配置的电源管理。

本概述涵盖了控制系统的高级架构和功能。有关详细的构建说明和特定机器人配置，请参阅[入门指南](wiki/Getting-Started)。有关各个子系统的实现细节，请参阅[硬件控制系统](wiki/Hardware-Control-Systems)和[通信系统](wiki/Communication-Systems)。

## 系统架构

GKD_Control系统围绕中央协调器模式构建，其中`Robot_ctrl`类作为所有机器人子系统的主要协调点。

### 核心组件架构

```mermaid
flowchart TD

RC["Robot_ctrl<br>主协调器"]
RS["Robot_set<br>共享状态对象"]
CHASSIS["Chassis::Chassis<br>移动控制"]
GIMBAL["Config::GimbalType<br>瞄准系统"]
SHOOT["Device::Shoot<br>射击控制"]
SUPER_CAP["Device::Super_Cap<br>电源管理"]
RC_CTRL["Device::Rc_Controller<br>遥控器"]
CV_CTRL["Device::Cv_controller<br>计算机视觉"]
REFEREE["Device::Dji_referee<br>比赛规则接口"]
THREADS["std::vector<br>并发执行"]

RC --> CHASSIS
RC --> GIMBAL
RC --> SHOOT
RC --> SUPER_CAP
RC --> RC_CTRL
RC --> CV_CTRL
RC --> REFEREE
RC --> THREADS
RS --> CHASSIS
RS --> GIMBAL
RS --> SHOOT
RS --> SUPER_CAP

subgraph subGraph3 ["线程管理"]
    THREADS
end

subgraph subGraph2 ["通信接口"]
    RC_CTRL
    CV_CTRL
    REFEREE
end

subgraph subGraph1 ["硬件子系统"]
    CHASSIS
    GIMBAL
    SHOOT
    SUPER_CAP
end

subgraph subGraph0 ["中央控制"]
    RC
    RS
    RC --> RS
end
```

**系统架构概述**
来源：[include/robot_controller.hpp L18-L48](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L18-L48)

`Robot_ctrl`类通过使用`Robot_set`的共享状态模式管理所有主要子系统，使组件之间能够松散耦合通信，同时保持集中控制流。

### 硬件管理框架

```mermaid
flowchart TD

HM["Hardware::Hardware_manager<br>通用IO管理"]
CB["Hardware::Callback<br>事件系统"]
CBK["Hardware::Callback_key<br>设备ID回调"]
TASK["task()<br>线程函数"]
SEND["send(Args...)<br>输出操作"]
JOIN["join()<br>线程同步"]
CAN_IO["CAN接口<br>电机控制"]
SERIAL_IO["串行接口<br>传感器通信"]
SOCKET_IO["套接字接口<br>网络通信"]

HM --> TASK
HM --> SEND
HM --> JOIN
TASK --> CAN_IO
TASK --> SERIAL_IO
TASK --> SOCKET_IO
CB --> CAN_IO
CBK --> SERIAL_IO

subgraph subGraph2 ["通信通道"]
    CAN_IO
    SERIAL_IO
    SOCKET_IO
end

subgraph subGraph1 ["IO设备生命周期"]
    TASK
    SEND
    JOIN
end

subgraph subGraph0 ["硬件管理器模式"]
    HM
    CB
    CBK
    HM --> CB
    HM --> CBK
end
```

**硬件管理架构**
来源：[doc/hardware_manager.md L1-L119](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/doc/hardware_manager.md#L1-L119)

该系统采用通用硬件管理框架，其中每个IO设备都实现了一个在自己线程中运行的`task()`函数，并使用回调机制进行硬件层和控制逻辑之间的事件驱动通信。

## 多机器人平台支持

GKD_Control通过编译时配置支持三种不同的机器人配置，使单一代码库能够针对不同的竞技机器人角色。

### 机器人配置系统

```mermaid
flowchart TD

XMAKE["xmake.lua<br>XMake构建"]
CMAKE["CMakeLists.txt<br>CMake构建"]
MAKE["Makefile<br>GNU Make"]
SENTRY_MACRO["CONFIG_SENTRY<br>双云台配置"]
HERO_MACRO["CONFIG_HERO<br>高功率配置"]
INFANTRY_MACRO["CONFIG_INFANTRY<br>标准配置"]
SENTRY["哨兵机器人<br>自主防御"]
HERO["英雄机器人<br>重型攻击"]
INFANTRY["步兵机器人<br>标准作战"]
GIMBAL_SENTRY["Gimbal::GimbalT<br>gimbal_left, gimbal_right"]
GIMBAL_STANDARD["Config::GimbalType<br>单云台"]

XMAKE --> SENTRY_MACRO
CMAKE --> INFANTRY_MACRO
MAKE --> HERO_MACRO
SENTRY_MACRO --> SENTRY
HERO_MACRO --> HERO
INFANTRY_MACRO --> INFANTRY
SENTRY --> GIMBAL_SENTRY
HERO --> GIMBAL_STANDARD
INFANTRY --> GIMBAL_STANDARD

subgraph subGraph3 ["专用组件"]
    GIMBAL_SENTRY
    GIMBAL_STANDARD
end

subgraph subGraph2 ["机器人变体"]
    SENTRY
    HERO
    INFANTRY
end

subgraph subGraph1 ["配置宏"]
    SENTRY_MACRO
    HERO_MACRO
    INFANTRY_MACRO
end

subgraph subGraph0 ["构建系统集成"]
    XMAKE
    CMAKE
    MAKE
end
```

**多机器人配置架构**
来源：[xmake.lua L4-L12](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua#L4-L12)

 [CMakeLists.txt L15](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/CMakeLists.txt#L15-L15)

 [include/robot_controller.hpp L43](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L43-L43)

配置系统使用预处理器宏（`CONFIG_SENTRY`、`CONFIG_HERO`、`CONFIG_INFANTRY`）来启用特定机器人的代码路径，例如通过`IFDEF(CONFIG_SENTRY, Gimbal::GimbalT gimbal_left, gimbal_right)`结构为哨兵机器人提供双云台支持。

## 关键系统功能

### 实时控制功能

| 功能 | 实现 | 目的 |
| --- | --- | --- |
| **电机控制** | CAN总线通信 | 底盘和云台电机的精确运动控制 |
| **传感器集成** | 串行接口 | IMU、编码器和传感器数据采集 |
| **计算机视觉** | UDP套接字接口 | 自动瞄准和目标跟踪集成 |
| **电源管理** | 超级电容控制 | 动态电源分配和能源优化 |
| **比赛合规性** | DJI裁判系统 | 比赛规则执行和状态监控 |
| **遥控控制** | 遥控器接口 | 手动操作员控制和紧急覆盖 |

### 通信架构

```mermaid
flowchart TD

APP_LAYER["应用层<br>Robot_ctrl协调"]
DEVICE_LAYER["设备层<br>硬件抽象"]
IO_LAYER["IO层<br>物理接口"]
CAN_PROTO["CAN协议<br>电机命令"]
SERIAL_PROTO["串行协议<br>传感器数据"]
UDP_PROTO["UDP协议<br>视觉数据"]
CAN_HW["CAN0/CAN1<br>物理CAN总线"]
UART_HW["UART设备<br>/dev/ttyACM*, /dev/IMU_*"]
ETH_HW["以太网<br>网络套接字"]

IO_LAYER --> CAN_PROTO
IO_LAYER --> SERIAL_PROTO
IO_LAYER --> UDP_PROTO
CAN_PROTO --> CAN_HW
SERIAL_PROTO --> UART_HW
UDP_PROTO --> ETH_HW

subgraph subGraph2 ["硬件接口"]
    CAN_HW
    UART_HW
    ETH_HW
end

subgraph subGraph1 ["协议栈"]
    CAN_PROTO
    SERIAL_PROTO
    UDP_PROTO
end

subgraph subGraph0 ["通信层"]
    APP_LAYER
    DEVICE_LAYER
    IO_LAYER
    APP_LAYER --> DEVICE_LAYER
    DEVICE_LAYER --> IO_LAYER
end
```

**通信协议栈**
来源：[include/robot_controller.hpp L5-L16](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L5-L16)

该系统实现了分层通信架构，硬件抽象使不同物理通信通道之间能够使用标准化接口。

## 构建系统和部署

GKD_Control支持多种构建系统，以适应不同的开发环境和部署工作流程。

### 构建系统支持

```mermaid
flowchart TD

XMAKE_BUILD["XMake构建<br>xmake build"]
CMAKE_BUILD["CMake构建<br>cmake && make"]
GNU_BUILD["GNU Make<br>make robot_type"]
TYPE_CONFIG["--type=sentry|hero|infantry<br>机器人类型选择"]
MODE_CONFIG["--mode=debug|release<br>构建模式"]
TARGET_CONFIG["机器人特定目标<br>二进制命名"]
SENTRY_BIN["sentry<br>哨兵机器人二进制文件"]
HERO_BIN["hero<br>英雄机器人二进制文件"]
INFANTRY_BIN["infantry<br>步兵机器人二进制文件"]
SERIAL_LIB["libserial.a<br>串行通信"]
THIRD_PARTY["3rdparty/<br>外部库"]

XMAKE_BUILD --> TYPE_CONFIG
CMAKE_BUILD --> MODE_CONFIG
GNU_BUILD --> TARGET_CONFIG
TYPE_CONFIG --> SENTRY_BIN
TYPE_CONFIG --> HERO_BIN
TYPE_CONFIG --> INFANTRY_BIN
XMAKE_BUILD --> SERIAL_LIB
CMAKE_BUILD --> THIRD_PARTY

subgraph Dependencies ["依赖项"]
    SERIAL_LIB
    THIRD_PARTY
end

subgraph subGraph2 ["输出制品"]
    SENTRY_BIN
    HERO_BIN
    INFANTRY_BIN
end

subgraph subGraph1 ["配置选项"]
    TYPE_CONFIG
    MODE_CONFIG
    TARGET_CONFIG
end

subgraph subGraph0 ["构建系统"]
    XMAKE_BUILD
    CMAKE_BUILD
    GNU_BUILD
end
```

**构建系统架构**
来源：[xmake.lua L14-L38](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/xmake.lua#L14-L38)

 [CMakeLists.txt L1-L34](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/CMakeLists.txt#L1-L34)

 [README.md L11-L49](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/README.md#L11-L49)

构建系统自动管理依赖项，编译特定机器人配置，并生成适当命名的二进制文件，以部署到目标机器人平台。
