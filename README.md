# simple-muduo

muduo 网络库的 Linux 精简版，基于 Reactor 模式的高性能 C++ 网络库。

本项目是对陈硕老师的 [muduo](https://github.com/chenshuo/muduo) 网络库的学习和精简实现。

## 特性

- 基于 Reactor 模式的事件驱动架构
- 使用 epoll 实现高效 I/O 多路复用
- 支持 TCP 服务器/客户端开发
- 非阻塞异步网络编程
- 简洁的 API 设计

## 核心组件

- **EventLoop**: 事件循环，负责事件分发
- **Channel**: 封装文件描述符和事件回调
- **TcpServer**: TCP 服务器
- **TcpConnection**: TCP 连接管理
- **Acceptor**: 接受新连接
- **Buffer**: 缓冲区读写

## 构建

```bash
mkdir build && cd build
cmake ..
make
```

## 示例

```cpp
#include "TcpServer.h"
#include "EventLoop.h"

int main() {
    EventLoop loop;
    TcpServer server(&loop, 8080);

    server.setConnectionCallback([](TcpConnection* conn) {
        // 处理连接
    });

    server.setMessageCallback([](TcpConnection* conn, BufferReader* buf) {
        // 处理消息
    });

    server.start();
    loop.loop();
    return 0;
}
```

## 许可

本项目仅供学习参考。
