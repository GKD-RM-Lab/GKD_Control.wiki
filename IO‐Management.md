# IO管理

> **相关源文件**
> * [.clang-format](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/.clang-format)
> * [include/hardware_callback.hpp](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/hardware_callback.hpp)
> * [include/io.hpp](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp)
> * [src/io/io.cc](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/src/io/io.cc)

## 目的和范围

IO管理系统提供了一个通用的设备抽象框架，可实现对硬件设备及其关联通信线程的集中管理。该系统处理整个机器人控制平台上的设备注册、线程生命周期管理和硬件交互的回调机制。

本页涵盖了核心IO设备管理框架和回调机制。有关特定通信协议，请参阅[CAN总线接口](wiki/Can-Bus-Interface)、[串行通信](wiki/Serial-Communication)和[网络通信](wiki/Network-Communication)。

## 核心IO管理架构

IO管理系统围绕一个基于模板的设备容器构建，该容器为设备操作提供线程安全的设备注册和自动线程管理。

```mermaid
flowchart TD

CB_BASE["CallbackBase<br>模板继承"]
CB_IMPL["Callback<br>多类型支持"]
CB_KEY["Callback_key<br>键控回调"]
IO_T["IO<T><br>通用设备容器"]
DEVICE_MAP["std::unordered_map<br>std::string, T*><br>设备注册表"]
THREAD_VEC["std::vector<br>IO线程池"]
CAN_DEV["CAN设备<br>电机控制器"]
SERIAL_DEV["串行设备<br>IMU、RC、裁判"]
SOCKET_DEV["套接字设备<br>自动瞄准、UI"]
REGISTER["insert()<br>设备注册"]
LOOKUP["operator[]<br>设备查找"]
TASK_EXEC["device.task()<br>线程执行"]

CAN_DEV --> REGISTER
SERIAL_DEV --> REGISTER
SOCKET_DEV --> REGISTER
REGISTER --> DEVICE_MAP
TASK_EXEC --> THREAD_VEC
DEVICE_MAP --> LOOKUP

subgraph subGraph2 ["设备操作"]
    REGISTER
    LOOKUP
    TASK_EXEC
    REGISTER --> TASK_EXEC
end

subgraph subGraph1 ["设备类型"]
    CAN_DEV
    SERIAL_DEV
    SOCKET_DEV
end

subgraph subGraph0 ["IO模板系统"]
    IO_T
    DEVICE_MAP
    THREAD_VEC
    IO_T --> DEVICE_MAP
    IO_T --> THREAD_VEC
end

subgraph subGraph3 ["回调系统"]
    CB_BASE
    CB_IMPL
    CB_KEY
    CB_BASE --> CB_IMPL
    CB_IMPL --> CB_KEY
end
```

**来源：** [include/io.hpp L12-L61](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L12-L61)

 [include/hardware_callback.hpp L9-L125](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/hardware_callback.hpp#L9-L125)

## 设备注册和生命周期

`IO<T>`模板类通过基于名称的注册表系统管理设备实例，并为每个注册的设备自动创建线程。

### 设备注册过程

| 方法 | 用途 | 线程创建 |
| --- | --- | --- |
| `insert(Args &&...args)` | 从构造函数参数创建设备 | 是 |
| `insert(T *device)` | 注册现有设备指针 | 是 |
| `insert(T &device)` | 注册现有设备引用 | 是 |

注册过程遵循以下步骤：

```

```

**来源：** [include/io.hpp L38-L56](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L38-L56)

### 设备查找和错误处理

设备访问使用重载的`operator[]`和基于字符串的设备名称：

```mermaid
flowchart TD

CLIENT["客户端代码"]
LOOKUP["io[#quot;device_name#quot;]"]
CHECK["data.find(key)"]
FOUND["找到设备<br>返回T*"]
NOT_FOUND["未找到设备<br>LOG_ERR + 返回nullptr"]
DEVICE["T* device"]
ERROR["运行时错误<br>空指针"]

CLIENT --> LOOKUP
LOOKUP --> CHECK
CHECK --> FOUND
CHECK --> NOT_FOUND
FOUND --> DEVICE
NOT_FOUND --> ERROR
```

**来源：** [include/io.hpp L29-L36](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L29-L36)

## 回调系统架构

回调系统提供了一个复杂的基于模板的机制，用于使用可变参数模板继承进行硬件设备通信。

### 回调基础层次结构

系统使用递归模板继承来同时支持多种回调类型：

```mermaid
flowchart TD

CB_ELEMENT["CallbackElement<Idx, T><br>类型提取器"]
INHERITED["Inherited::ListType<br>递归解析"]
CB_MULTI["CallbackBase<Head, Args...><br>多种类型"]
CB_SINGLE["CallbackBase<Head><br>单一类型"]
CB_IMPL_MULTI["Callback<Head, Sec, Args...><br>多类型回调"]
CB_IMPL_SINGLE["Callback<Head><br>单类型回调"]
CB_KEY_IMPL["Callback_key<Key, Args...><br>键控回调"]

CB_MULTI --> CB_IMPL_MULTI
CB_SINGLE --> CB_IMPL_SINGLE

subgraph subGraph2 ["实现类"]
    CB_IMPL_MULTI
    CB_IMPL_SINGLE
    CB_KEY_IMPL
    CB_KEY_IMPL --> CB_IMPL_MULTI
end

subgraph subGraph0 ["模板特化"]
    CB_MULTI
    CB_SINGLE
    CB_MULTI --> CB_SINGLE
end

subgraph subGraph1 ["类型解析"]
    CB_ELEMENT
    INHERITED
    CB_ELEMENT --> INHERITED
end
```

**来源：** [include/hardware_callback.hpp L11-L49](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/hardware_callback.hpp#L11-L49)

### 回调注册和执行

回调系统支持直接基于类型的回调和基于键的回调路由：

| 回调类型 | 注册方法 | 执行方法 | 用例 |
| --- | --- | --- | --- |
| 直接类型 | `register_callback<T>(fun)` | `callback(val)` | 单设备响应 |
| 键控 | `register_callback_key(key, fun)` | `callback_key(key, args...)` | 多设备路由 |

```mermaid
flowchart TD

REG_DIRECT["register_callback<T><br>(std::function<void(const T&)>)"]
REG_KEY["register_callback_key<br>(Key, std::function)"]
CB_FUN["callback_fun<br>直接函数"]
CB_MAP["callback_map<br>std::map<Key, Function>"]
EXEC_DIRECT["callback(const T& val)<br>直接执行"]
EXEC_KEY["callback_key(key, args...)<br>键控执行"]

REG_DIRECT --> CB_FUN
REG_KEY --> CB_MAP
CB_FUN --> EXEC_DIRECT
CB_MAP --> EXEC_KEY

subgraph subGraph2 ["执行阶段"]
    EXEC_DIRECT
    EXEC_KEY
end

subgraph Storage ["存储"]
    CB_FUN
    CB_MAP
end

subgraph subGraph0 ["注册阶段"]
    REG_DIRECT
    REG_KEY
end
```

**来源：** [include/hardware_callback.hpp L56-L123](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/hardware_callback.hpp#L56-L123)

## 线程管理和生命周期

IO系统通过RAII原则自动管理设备线程，并在销毁时进行适当的清理。

### 线程创建和管理

每个注册的设备都会收到自己的专用线程，该线程执行设备的`task()`方法：

```

```

析构函数通过在清除容器之前分离所有活动线程来确保正确的线程清理：

**来源：** [include/io.hpp L22-L27](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L22-L27)

 [include/io.hpp L55](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L55-L55)

## 使用模式和集成

### 全局IO实例管理

系统通过全局实例为不同设备类型提供模板特化：

```mermaid
flowchart TD

IO_CAN["io<Can_interface><br>CAN设备管理器"]
IO_SERIAL["io<Serial_interface><br>串行设备管理器"]
IO_SOCKET["io<Socket_interface><br>网络设备管理器"]
ACCESS["io[#quot;device_name#quot;]<br>基于字符串的查找"]
DEVICE_PTR["T* device<br>设备指针"]
DEVICE_OPS["device->method()<br>设备操作"]

IO_CAN --> ACCESS
IO_SERIAL --> ACCESS
IO_SOCKET --> ACCESS

subgraph subGraph1 ["设备访问模式"]
    ACCESS
    DEVICE_PTR
    DEVICE_OPS
    ACCESS --> DEVICE_PTR
    DEVICE_PTR --> DEVICE_OPS
end

subgraph subGraph0 ["全局模板实例"]
    IO_CAN
    IO_SERIAL
    IO_SOCKET
end
```

### 与硬件系统集成

IO管理系统与更广泛的硬件控制架构集成：

```mermaid
flowchart TD

ROBOT_CTRL["Robot_ctrl<br>主协调器"]
CHASSIS["底盘控制"]
GIMBAL["云台控制"]
SHOOT["发射控制"]
IO_MGR["IO<T>管理器<br>设备容器"]
CB_SYS["回调系统<br>事件处理"]
CAN_HW["CAN硬件<br>电机控制器"]
SERIAL_HW["串行硬件<br>传感器"]
NET_HW["网络硬件<br>视觉系统"]

CHASSIS --> IO_MGR
GIMBAL --> IO_MGR
SHOOT --> IO_MGR
CB_SYS --> CAN_HW
CB_SYS --> SERIAL_HW
CB_SYS --> NET_HW

subgraph subGraph2 ["硬件层"]
    CAN_HW
    SERIAL_HW
    NET_HW
end

subgraph subGraph1 ["IO层"]
    IO_MGR
    CB_SYS
    IO_MGR --> CB_SYS
end

subgraph subGraph0 ["控制系统"]
    ROBOT_CTRL
    CHASSIS
    GIMBAL
    SHOOT
    ROBOT_CTRL --> CHASSIS
    ROBOT_CTRL --> GIMBAL
    ROBOT_CTRL --> SHOOT
end
```

**来源：** [include/io.hpp L59-L61](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L59-L61)

 [include/io.hpp L8-L10](https://github.com/GKD-RM-Lab/GKD_Control/blob/8727d16e/include/io.hpp#L8-L10)
