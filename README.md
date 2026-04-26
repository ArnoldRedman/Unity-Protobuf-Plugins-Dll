# Unity Protobuf Plugins DLL

这是教学用的 Unity Protobuf 插件包。它主要解决两个问题：

1. Unity 客户端运行时需要 `Google.Protobuf.dll` 以及相关依赖 DLL。
2. 客户端和服务端需要用同一份 `.proto` 文件生成 C# 协议代码。

这个仓库不是一个完整游戏工程，而是给课程项目复制使用的 Protobuf 工具包。

## 目录结构

```text
Unity-Protobuf-Plugins-Dll/
├─ Plugins/
│  └─ Protobuf/
│     ├─ Google.Protobuf.dll
│     ├─ System.Buffers.dll
│     ├─ System.Memory.dll
│     ├─ System.Numerics.Vectors.dll
│     └─ System.Runtime.CompilerServices.Unsafe.dll
└─ protobuf/
   ├─ bin/
   │  └─ protoc.exe
   ├─ include/
   │  └─ google/protobuf/*.proto
   ├─ protos/
   │  └─ NetworkMessage.proto
   ├─ output/
   │  └─ csharp/
   └─ build_proto.bat
```

## 每个目录是干什么的

### Plugins/Protobuf

这是 Unity 客户端运行 Protobuf 需要的 DLL。

学生需要把整个目录复制到 Unity 工程里：

```text
你的Unity工程/
└─ Assets/
   └─ Plugins/
      └─ Protobuf/
         ├─ Google.Protobuf.dll
         ├─ System.Buffers.dll
         ├─ System.Memory.dll
         ├─ System.Numerics.Vectors.dll
         └─ System.Runtime.CompilerServices.Unsafe.dll
```

复制后 Unity 里应该能看到：

```text
Assets/Plugins/Protobuf/Google.Protobuf.dll
```

如果没有这些 DLL，Unity 客户端代码里使用：

```csharp
using Google.Protobuf;
```

会编译失败。

### protobuf/bin

这里放的是 `protoc.exe`。

`protoc` 是 Protobuf 官方编译器，用来把 `.proto` 文件生成 C# 代码。

学生不需要手动打开它，通常只需要运行：

```bat
protobuf\build_proto.bat
```

### protobuf/include

这里放的是 Protobuf 官方 well-known types。

例如：

```text
google/protobuf/timestamp.proto
google/protobuf/empty.proto
google/protobuf/wrappers.proto
```

当前课程的 `NetworkMessage.proto` 不一定都会用到它们，但保留这个目录更完整。

### protobuf/protos

这里放项目自己的协议文件。

当前示例：

```text
protobuf/protos/NetworkMessage.proto
```

课程里客户端和服务端都应该使用同一份 `.proto` 文件。

不要客户端一份、服务端一份各改各的，否则很容易出现协议不一致。

### protobuf/output/csharp

这里是 `protoc` 生成出来的 C# 协议代码。

例如：

```text
protobuf/output/csharp/NetworkMessage.cs
```

这个文件会被 Unity 客户端和服务端代码引用。

在 SampleFrameSync 课程项目里，生成脚本还会把 C# 文件复制到：

```text
SampleFrameSync_Client/Assets/Scripts/Generated/
```

## 在 Unity 工程里应该放到哪里

如果你是从空 Unity 工程开始，请这样放：

```text
你的Unity工程/
└─ Assets/
   ├─ Plugins/
   │  └─ Protobuf/
   │     ├─ Google.Protobuf.dll
   │     ├─ System.Buffers.dll
   │     ├─ System.Memory.dll
   │     ├─ System.Numerics.Vectors.dll
   │     └─ System.Runtime.CompilerServices.Unsafe.dll
   └─ Scripts/
      └─ Generated/
         └─ NetworkMessage.cs
```

其中：

- `Assets/Plugins/Protobuf`：放 DLL。
- `Assets/Scripts/Generated`：放 `.proto` 生成的 C# 协议代码。

## protobuf 目录应该放到哪里

建议把 `protobuf` 目录放在项目根目录，而不是放进 Unity `Assets`。

推荐结构：

```text
你的项目根目录/
├─ 你的Unity客户端工程/
├─ 你的服务端工程/
└─ protobuf/
   ├─ bin/
   ├─ include/
   ├─ protos/
   ├─ output/
   └─ build_proto.bat
```

原因：

```text
protobuf 是客户端和服务端共用的协议工具目录。
它不是 Unity 资源，不需要被 Unity 导入。
```

## 如何生成 C# 协议代码

修改 `.proto` 后，运行：

```bat
protobuf\build_proto.bat
```

脚本会做几件事：

1. 找到 `protobuf/protos` 下面所有 `.proto` 文件。
2. 使用 `protobuf/bin/protoc.exe` 生成 C# 文件。
3. 输出到 `protobuf/output/csharp`。
4. 在 SampleFrameSync 教学项目里，额外复制到 Unity 的 `Assets/Scripts/Generated`。

如果你的工程目录和 SampleFrameSync 不一样，需要根据自己的目录修改 `build_proto.bat` 里的：

```bat
set "UNITY_GENERATED_DIR=%ROOT_DIR%\SampleFrameSync_Client\Assets\Scripts\Generated"
```

改成你自己的 Unity 客户端路径。

## 使用流程

推荐课堂流程：

1. 先把 `Plugins/Protobuf` 复制到 Unity：

```text
Assets/Plugins/Protobuf
```

2. 把 `protobuf` 目录放到项目根目录。

3. 在 `protobuf/protos` 里编写协议文件，例如：

```text
NetworkMessage.proto
```

4. 运行：

```bat
protobuf\build_proto.bat
```

5. Unity 客户端引用生成代码：

```csharp
using FrameSync.Protocol;
```

6. 服务端也引用同一份生成代码或同一份 `.proto` 生成出的 C# 文件。

## 为什么课程要用 Protobuf

Protobuf 的作用是把结构化消息变成二进制数据。

例如我们在 C# 里写：

```csharp
var req = new JoinRoomReq
{
    RoomId = "default",
    Nickname = "Player"
};
```

发送前会变成：

```text
byte[]
```

接收方再反序列化回：

```csharp
JoinRoomReq
```

在帧同步课程里，Protobuf 主要用来定义：

- 握手消息
- 进房消息
- 玩家加入 / 离开
- 玩家输入
- 服务端权威帧
- 状态 hash
- 重同步消息

## 和 Unity 的关系

Unity 本身不会自动带 `Google.Protobuf.dll`。

所以我们需要把这些 DLL 放到：

```text
Assets/Plugins/Protobuf
```

这样 Unity 编译脚本时才能找到 Protobuf 运行时。

## 和服务端的关系

.NET 服务端通常可以直接通过 NuGet 引入：

```bash
dotnet add package Google.Protobuf
```

但为了让学生看清楚客户端和服务端使用的是同一套协议，本仓库也保留了：

```text
protobuf/protos/NetworkMessage.proto
protobuf/output/csharp/NetworkMessage.cs
```

服务端可以选择：

1. 引用 NuGet 的 `Google.Protobuf`。
2. 使用同一份 `.proto` 生成 C# 协议代码。

## 常见问题

### Unity 报错：找不到 Google.Protobuf

检查是否已经复制：

```text
Assets/Plugins/Protobuf/Google.Protobuf.dll
```

同时确认其它依赖 DLL 也在同一目录。

### 修改 proto 后，Unity 代码没变化

需要重新运行：

```bat
protobuf\build_proto.bat
```

并确认新的 `.cs` 文件已经复制到：

```text
Assets/Scripts/Generated/
```

### 客户端和服务端协议不一致

常见原因：

- 只改了客户端的 `.proto`。
- 只重新生成了客户端代码，没有重新生成服务端代码。
- 客户端和服务端引用了不同版本的 `NetworkMessage.cs`。

解决方式：

```text
客户端和服务端永远使用同一份 proto。
每次改 proto 后，两边都重新生成。
```

## 教学建议

给学生讲的时候可以这样分层：

```text
Protobuf 插件 DLL：让 Unity 能运行 Protobuf。
protoc.exe：把 proto 文件生成 C#。
NetworkMessage.proto：我们自己制定的通信协议。
NetworkMessage.cs：生成出来的 C# 协议类。
```

不要一开始就讲太多 Protobuf 语法。

建议顺序：

1. 先让学生知道 Unity 为什么需要 DLL。
2. 再让学生知道 `.proto` 是客户端和服务端共同的协议合同。
3. 再运行 `build_proto.bat` 生成 C#。
4. 最后再解释 `BasePacket`、`Header`、`Body bytes`。
