<!--

## 概述

本文旨在为实现 Scaffolding-MC - MiraiCL 扩展协议官方的技术规范。

## 基本约定

所有数据包使用 Scaffolding-MC 标准数据包格式，并使用 UTF-8 进行编解码。

命名空间统一为 miraicl 或 miraicl_event (事件用)。

带有加密标记的协议必须先执行握手，并在加密数据后方添加 0x0A 作为标记。

## 握手协议

请求类型：miraicl:handshake

请求载荷：

```json
{
    "publicKey":"RSA 4096 加密密钥（用于标识用户身份）"
}
```

响应：

### 成功：

状态码：0

响应内容：

```json
{
    "currentKey":""
}
```

### 失败：

 - 128: 无效的加密密钥。

 - 129: 操作被拒绝。

-->