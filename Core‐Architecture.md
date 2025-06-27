# 核心架构

> **相关源文件**
> * [CMakeLists.txt](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/CMakeLists.txt)
> * [include/robot_controller.hpp](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp)
> * [src/main.cc](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/main.cc)
> * [src/robot_controller/robot_controller.cc](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc)

## 目的和范围

本文档描述了GKD_Control系统的中央控制架构，重点关注`Robot_ctrl`类如何通过共享状态管理来协调机器人操作和子系统交互。这包括主控制循环、线程模型和初始化序列。

有关特定硬件控制实现的信息，请参阅[硬件控制系统](wiki/Hardware-Control-Systems)。有关通信协议的详细信息，请参阅[通信系统](wiki/Communication-Systems)。有关特定于机器人的配置，请参阅[机器人配置](wiki/Robot-Configuration)。

## 中央协调器

`Robot_ctrl`类作为所有机器人操作的主要协调器，管理子系统生命周期并通过共享状态架构协调组件间通信。

### Robot_ctrl类结构

```

```

**来源：** [include/robot_controller.hpp L21-L48](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L21-L48)

 [src/robot_controller/robot_controller.cc L10-L19](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L10-L19)

### 系统初始化流程

机器人初始化遵循结构化序列，确保正确的子系统启动和依赖关系解析：

```mermaid
sequenceDiagram
  participant main()
  participant Robot_ctrl
  participant 硬件层
  participant 子系统
  participant 线程池

  main()->>Robot_ctrl: "Robot_ctrl robot"
  main()->>Robot_ctrl: "load_hardware()"
  Robot_ctrl->>硬件层: "IO::io<CAN>.insert()"
  Robot_ctrl->>硬件层: "IO::io<SERIAL>.insert()"
  Robot_ctrl->>硬件层: "IO::io<SOCKET>.insert()"
  main()->>Robot_ctrl: "start_init()"
  Robot_ctrl->>子系统: "rc_controller.init(robot_set)"
  Robot_ctrl->>子系统: "referee.init(robot_set)"
  Robot_ctrl->>子系统: "super_cap.init(...)"
  Robot_ctrl->>子系统: "chassis.init(robot_set)"
  Robot_ctrl->>子系统: "gimbal.init(robot_set)"
  Robot_ctrl->>硬件层: "DJIMotorManager::start()"
  Robot_ctrl->>线程池: "gimbal.init_task()"
  main()->>Robot_ctrl: "init_join()"
  Robot_ctrl->>线程池: "threads.clear()"
  main()->>Robot_ctrl: "robot_set->set_mode(ROBOT_FOLLOW_GIMBAL)"
  main()->>Robot_ctrl: "start()"
  Robot_ctrl->>线程池: "gimbal.task()"
  Robot_ctrl->>线程池: "chassis.task()"
  Robot_ctrl->>线程池: "referee.task()"
  Robot_ctrl->>线程池: "referee.task_ui()"
  main()->>Robot_ctrl: "join()"
```

**来源：** [src/main.cc L7-L22](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/main.cc#L7-L22)

 [src/robot_controller/robot_controller.cc L23-L65](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L23-L65)

## 线程架构

系统采用多线程架构，其中每个主要子系统都在自己的线程中运行，通过共享的`Robot_set`状态对象进行协调。

### 线程管理模型

| 线程类型 | 函数 | 用途 | 频率 |
| --- | --- | --- | --- |
| 主线程 | `main()` | 系统生命周期管理 | 一次性 |
| 云台线程 | `Config::GimbalType::task` | 实时云台控制 | ~1kHz |
| 底盘线程 | `Chassis::Chassis::task` | 底盘运动控制 | ~1kHz |
| 裁判线程 | `Device::Dji_referee::task` | 游戏数据处理 | ~100Hz |
| UI线程 | `Device::Dji_referee::task_ui` | 显示更新 | ~50Hz |
| 电机线程 | `Hardware::DJIMotorManager` | 电机通信 | ~1kHz |

### 特定于配置的线程

系统支持基于机器人配置的条件线程实例化：

```mermaid
flowchart TD

Robot_ctrl["Robot_ctrl::start()"]
CheckConfig["配置类型"]
StandardThreads["标准线程池"]
SentryThreads["哨兵线程池"]
GimbalThread["gimbal.task()"]
ChassisThread["chassis.task()"]
RefereeThread["referee.task()"]
UIThread["referee.task_ui()"]
GimbalLeftThread["gimbal_left.task()"]
GimbalRightThread["gimbal_right.task()"]
SharedState["Robot_set"]

Robot_ctrl --> CheckConfig
CheckConfig --> StandardThreads
CheckConfig --> SentryThreads
StandardThreads --> GimbalThread
StandardThreads --> ChassisThread
StandardThreads --> RefereeThread
StandardThreads --> UIThread
SentryThreads --> GimbalThread
SentryThreads --> ChassisThread
SentryThreads --> RefereeThread
SentryThreads --> UIThread
SentryThreads --> GimbalLeftThread
SentryThreads --> GimbalRightThread
GimbalThread --> SharedState
ChassisThread --> SharedState
RefereeThread --> SharedState
UIThread --> SharedState
GimbalLeftThread --> SharedState
GimbalRightThread --> SharedState
```

**来源：** [src/robot_controller/robot_controller.cc L51-L60](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L51-L60)

 [include/robot_controller.hpp L43](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L43-L43)

## 硬件抽象层

核心架构通过IO管理系统提供硬件抽象，从而实现对不同通信接口的统一访问。

### IO接口初始化

`load_hardware()`方法根据机器人配置建立通信通道：

```mermaid
flowchart TD

LoadHardware["Robot_ctrl::load_hardware()"]
CANInit["CAN接口设置"]
SerialInit["串行接口设置"]
SocketInit["套接字接口设置"]
CANDevices["IO::io.insert(name)"]
SerialDevices["IO::io.insert(name, baud, timeout)"]
SocketDevices["IO::io.insert(name)"]
ConfigCanInitList["Config::CanInitList"]
ConfigSerialInitList["Config::SerialInitList"]
ConfigSocketInitList["Config::SocketInitList"]

LoadHardware --> CANInit
LoadHardware --> SerialInit
LoadHardware --> SocketInit
CANInit --> CANDevices
SerialInit --> SerialDevices
SocketInit --> SocketDevices
CANDevices --> ConfigCanInitList
SerialDevices --> ConfigSerialInitList
SocketDevices --> ConfigSocketInitList
```

**来源：** [src/robot_controller/robot_controller.cc L67-L77](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L67-L77)

## 共享状态管理

`Robot_set`对象作为中央数据中心，在子系统之间实现松散耦合的通信，同时保持线程安全和数据一致性。

### 状态对象集成

每个子系统在初始化期间都会收到一个指向`Robot_set`的共享指针，从而可以读/写访问集中式状态：

| 子系统 | 初始化调用 | 状态访问模式 |
| --- | --- | --- |
| 遥控器控制器 | `rc_controller.init(robot_set)` | 输入处理 → 状态更新 |
| 裁判系统 | `referee.init(robot_set)` | 游戏数据 → 状态更新 |
| 底盘控制 | `chassis.init(robot_set)` | 状态读取 → 电机命令 |
| 云台控制 | `gimbal.init(robot_set)` | 状态读取 → 伺服命令 |
| 超级电容 | `super_cap.init(..., robot_set)` | 电源管理 ↔ 状态 |

**来源：** [src/robot_controller/robot_controller.cc L27-L37](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L27-L37)

 [include/robot_controller.hpp L36](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/robot_controller.hpp#L36-L36)

## 生命周期管理

机器人控制器实现了一个结构化的生命周期，具有不同的阶段，用于硬件设置、子系统初始化和操作执行：

1. **构建阶段**：使用配置参数实例化组件
2. **硬件加载**：IO接口建立和设备发现
3. **初始化阶段**：子系统设置和共享状态绑定
4. **操作阶段**：多线程执行控制循环
5. **关闭阶段**：线程清理和资源释放

该架构确保了在不同机器人配置和部署场景下的确定性启动行为和适当的资源管理。

**来源：** [src/main.cc L8-L21](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/main.cc#L8-L21)

 [src/robot_controller/robot_controller.cc L10-L78](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/robot_controller/robot_controller.cc#L10-L78)
