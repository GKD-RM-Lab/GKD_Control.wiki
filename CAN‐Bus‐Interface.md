# CAN总线接口

> **相关源文件**
> * [include/can.hpp](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/can.hpp)
> * [src/hardware/can.cc](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc)

CAN总线接口为机器人系统中的DJI电机和其他支持CAN的硬件组件提供低级通信能力。该接口实现了Linux SocketCAN协议，以在控制系统和物理执行器之间建立可靠的实时通信通道。

本文档涵盖了CAN通信层的实现和硬件集成。有关特定于电机的控制算法，请参阅[硬件控制系统](wiki/Hardware-Control-Systems)。有关基于串行的传感器通信，请参阅[串行通信](wiki/Serial-Communication)。

## 系统架构

CAN总线接口作为控制软件和硬件组件之间的双向通信桥梁。系统通常采用双CAN总线来隔离不同的子系统并确保通信可靠性。

### CAN总线布局

```mermaid
flowchart TD

RC["Robot_ctrl<br>主控制器"]
GM["云台控制"]
CH["底盘控制"]
SH["发射控制"]
CAN0["Can_interface<br>CAN0总线"]
CAN1["Can_interface<br>CAN1总线"]
CM0["底盘电机<br>ID 0x201-0x204"]
CM1["底盘电机<br>ID 0x205-0x208"]
GM_YAW["云台偏航<br>ID 0x205"]
GM_PITCH["云台俯仰<br>ID 0x206"]
FRICTION["摩擦轮电机<br>ID 0x201-0x202"]
TRIGGER["拨弹电机<br>ID 0x207"]

CH --> CAN0
GM --> CAN1
SH --> CAN1
CAN0 --> CM0
CAN0 --> CM1
CAN1 --> GM_YAW
CAN1 --> GM_PITCH
CAN1 --> FRICTION
CAN1 --> TRIGGER

subgraph subGraph2 ["硬件层"]
    CM0
    CM1
    GM_YAW
    GM_PITCH
    FRICTION
    TRIGGER
end

subgraph subGraph1 ["CAN接口层"]
    CAN0
    CAN1
end

subgraph subGraph0 ["控制系统"]
    RC
    GM
    CH
    SH
    RC --> GM
    RC --> CH
    RC --> SH
end
```

**来源：** [include/can.hpp L1-L43](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/can.hpp#L1-L43)

 [src/hardware/can.cc L1-L65](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L1-L65)

### 类架构

`Can_interface`类通过基于回调的架构提供核心通信功能，该架构支持异步消息处理。

```mermaid
flowchart TD

CI["Can_interface<br>IO::Can_interface"]
INIT["init()<br>套接字设置"]
TASK["task()<br>读取循环"]
SEND["send()<br>帧传输"]
CB["Callback_key<br>消息路由"]
SOCK["CAN套接字<br>PF_CAN/SOCK_RAW"]
FRAME["can_frame<br>Linux CAN帧"]
BIND["套接字绑定<br>接口绑定"]
CANBUS["物理CAN总线<br>can0/can1"]
MOTORS["DJI电机<br>各种ID"]

INIT --> SOCK
TASK --> FRAME
SEND --> FRAME
BIND --> CANBUS
FRAME --> CB

subgraph subGraph2 ["硬件接口"]
    CANBUS
    MOTORS
    CANBUS --> MOTORS
end

subgraph subGraph1 ["Linux CAN栈"]
    SOCK
    FRAME
    BIND
    SOCK --> BIND
end

subgraph subGraph0 ["Can_interface类"]
    CI
    INIT
    TASK
    SEND
    CB
    CI --> INIT
    CI --> TASK
    CI --> SEND
    CI --> CB
end
```

**来源：** [include/can.hpp L20-L39](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/can.hpp#L20-L39)

 [src/hardware/can.cc L9-L15](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L9-L15)

## Can_interface实现

### 构造函数和初始化

`Can_interface`构造函数通过创建Linux CAN套接字并将其绑定到特定的网络接口来建立通信通道。

| 组件 | 类型 | 用途 |
| --- | --- | --- |
| `soket_id` | `int` | Linux套接字文件描述符 |
| `addr` | `sockaddr_can*` | CAN套接字地址结构 |
| `ifr` | `ifreq*` | 网络接口请求结构 |
| `frame_r` | `can_frame` | 接收到的CAN帧缓冲区 |
| `init_flag` | `bool` | 初始化状态指示器 |

**来源：** [include/can.hpp L30-L35](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/can.hpp#L30-L35)

 [src/hardware/can.cc L9-L15](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L9-L15)

### 套接字创建和绑定

初始化过程遵循标准的Linux SocketCAN协议：

1. **套接字创建**：使用`PF_CAN`族创建原始CAN套接字
2. **接口解析**：将CAN通道名称映射到系统接口索引
3. **地址配置**：设置CAN地址族和接口绑定
4. **套接字绑定**：将套接字绑定到指定的CAN接口

```mermaid
sequenceDiagram
  participant Can_interface
  participant Linux系统
  participant CAN硬件

  Can_interface->>Linux系统: socket(PF_CAN, SOCK_RAW, CAN_RAW)
  Linux系统-->>Can_interface: socket_id
  Can_interface->>Linux系统: ioctl(SIOCGIFINDEX, "can0")
  Linux系统-->>Can_interface: interface_index
  Can_interface->>Linux系统: bind(socket_id, addr)
  Linux系统-->>Can_interface: binding_success
  Can_interface->>Can_interface: init_flag = true
  loop [消息处理]
    Can_interface->>Linux系统: read(socket_id, &frame)
    Linux系统-->>CAN硬件: CAN帧请求
    CAN硬件-->>Linux系统: CAN帧数据
    Linux系统-->>Can_interface: frame_data
    Can_interface->>Can_interface: callback_key(frame.can_id, frame)
  end
```

**来源：** [src/hardware/can.cc L17-L36](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L17-L36)

### 帧接收和回调系统

`task()`方法实现了主要的消息接收循环，连续运行以处理传入的CAN帧并通过回调系统进行路由。

#### 消息处理流程

```mermaid
flowchart TD

START["task()入口点"]
INIT_CHECK["init_flag == true"]
READ_FRAME["read(soket_id, &frame_r)"]
READ_SUCCESS["read() > 0"]
ERROR_LOG["LOG_ERR('读取错误')"]
CALLBACK["callback_key(frame_r.can_id, frame_r)"]
CONTINUE["继续循环"]

START --> INIT_CHECK
INIT_CHECK --> CONTINUE
INIT_CHECK --> READ_FRAME
READ_FRAME --> READ_SUCCESS
READ_SUCCESS --> ERROR_LOG
READ_SUCCESS --> CALLBACK
ERROR_LOG --> CONTINUE
CALLBACK --> CONTINUE
CONTINUE --> INIT_CHECK
```

**来源：** [src/hardware/can.cc L43-L56](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L43-L56)

### 帧传输

`send()`方法提供同步CAN帧传输功能，将帧直接写入绑定的套接字接口。

**来源：** [src/hardware/can.cc L58-L62](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L58-L62)

## 硬件集成

### 电机通信协议

CAN总线接口主要使用标准化的CAN帧格式与DJI电机控制器通信。每个电机都分配了一个唯一的CAN ID用于寻址和控制。

| 电机类型 | CAN ID范围 | 总线分配 | 用途 |
| --- | --- | --- | --- |
| DJI 3508 | 0x201-0x204 | CAN0 | 底盘轮 |
| DJI 3508 | 0x205-0x208 | CAN0 | 扩展底盘 |
| DJI 6020 | 0x205 | CAN1 | 云台偏航 |
| DJI 3508/2006 | 0x206 | CAN1 | 云台俯仰 |
| 摩擦轮电机 | 0x201-0x202 | CAN1 | 发射系统 |
| 拨弹电机 | 0x207 | CAN1 | 发射系统 |

**来源：** 基于系统架构分析

### 回调注册

继承自`Callback_key<uint32_t, can_frame>`使硬件子系统能够为特定的CAN ID注册回调函数，从而在不同的控制系统中实现模块化消息处理。

```mermaid
flowchart TD

REG["callback_key()<br>消息路由器"]
ID1["CAN ID 0x201<br>底盘电机1"]
ID2["CAN ID 0x205<br>云台偏航"]
ID3["CAN ID 0x206<br>云台俯仰"]
CH_HANDLER["底盘处理程序<br>电机反馈"]
GM_HANDLER["云台处理程序<br>位置控制"]
SH_HANDLER["发射处理程序<br>触发控制"]

ID1 --> CH_HANDLER
ID2 --> GM_HANDLER
ID3 --> GM_HANDLER
ID3 --> SH_HANDLER

subgraph subGraph1 ["处理函数"]
    CH_HANDLER
    GM_HANDLER
    SH_HANDLER
end

subgraph subGraph0 ["回调注册"]
    REG
    ID1
    ID2
    ID3
    REG --> ID1
    REG --> ID2
    REG --> ID3
end
```

**来源：** [include/can.hpp L20](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/can.hpp#L20-L20)

 [src/hardware/can.cc L53](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L53-L53)

## 配置和部署

### CAN接口命名

构造函数接受一个字符串参数，指定Linux CAN接口名称（通常为“can0”或“can1”），从而在不同的机器人平台上实现灵活的硬件配置。

### 错误处理

该实现包括对常见故障模式的错误处理：

* 套接字创建失败会导致程序终止
* 绑定失败会终止并显示错误消息
* 读取失败会被记录，但不会中断操作

**来源：** [src/hardware/can.cc L19-L21](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L19-L21)

 [src/hardware/can.cc L31-L33](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L31-L33)

 [src/hardware/can.cc L47-L49](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/hardware/can.cc#L47-L49)
