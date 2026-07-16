# 参与贡献

## 开发环境

- 言序 1.1.6 或更高的 1.x 稳定版；
- Git；
- 不需要第三方包、数据库或网络服务。

## 本地验证

在仓库根目录执行：

```sh
yanxu 包 .

find src tests examples benchmarks -type f -name '*.yx' -print | while IFS= read -r file; do
  yanxu 格 "$file" | cmp - "$file"
  yanxu 查 "$file"
done

yanxu 试 tests --json

for file in tests/*.yx examples/*.yx benchmarks/*.yx; do
  yanxu 字节 "$file"
done

yanxu 文 src/言容.yx /tmp/API.md
cmp docs/API.md /tmp/API.md

yanxu 包 更新 .
yanxu 编 . -o /tmp/yanxu-collections.yxb --release
```

## 规格要求

- 容器改动覆盖正常、空容器、保存空值、容量满载、清空和失败后状态。
- 队列与双端队列改动覆盖足以触发多次压缩或重平衡的序列。
- 优先队列改动覆盖不同优先级、同级稳定、空值、快照和容量。
- LRU 改动覆盖读取触碰、查看不触碰、更新、淘汰、缺失和空值。
- 算法改动覆盖空列、单项、重复、不同长度、来源不变、回调失败和资源放大。
- 新增抛出路径使用稳定`YANRONG_`代码，并尽可能提供无异常对应入口。

## 性能约束

不得让下列核心性质退化：

- 栈尾操作为常数时间；
- 队列和双端队列端操作为摊还常数时间；
- 优先队列加入和取出为对数时间；
- 稳定排序为`O(n log n)`且等价项不重排；
- 泛型二次算法在默认比较预算内可预测失败。

更改数据表示或默认预算时，必须重跑`benchmarks/`全部工作负载，并更新架构、性能、安全与迁移文档。

## 公共 API

公开名称、参数顺序、返回形状、顺序语义和逻辑错误代码都属于 1.x 兼容边界。新增公开 API 后执行`yanxu 文`重新生成`docs/API.md`，并同步 README、指南、兼容策略和更新记录。

不要把实现辅助法声明为公开。必须改变 1.x 稳定边界时，先记录迁移路径并按主版本变更处理。

## 提交粒度

每个提交聚焦一个可验证步骤。不要把无关格式化、行为改动和文档重写混在同一提交。提交前检查作者、提交者、标题和正文元数据符合仓库约定。
