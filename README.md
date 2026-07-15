# 言容

言容（`yanxu-collections`）为言序补充工程常用容器与集合算法。实现全部使用言序，不申请文件、网络、环境、进程或原生扩展权限。

## 安装

使用言包添加到当前项目：

```sh
yanbao add 言容 --git https://github.com/yanxulang/yanxu-collections.git --version '^0.1'
```

主要能力：

- 栈、游标队列、双端队列与保持插入顺序的集合；
- 稳定优先队列（同优先级按加入次序）；
- 固定容量的最近最少使用缓存；
- 去重、并集、交集、差集、分块、滑动窗口、一级压平和拉链。

```yanxu
引「包:言容」为 言容；

定 待办 为 言容.优先队列（）；
待办.加入（「普通任务」，10）.加入（「紧急任务」，1）；
言 待办.取出（）；
```

```sh
yanxu 查 src/言容.yx
yanxu 试 tests
yanxu 字节 tests/容器.yx
```

公共接口见 [docs/API.md](docs/API.md)。本项目采用 MIT 许可证。
