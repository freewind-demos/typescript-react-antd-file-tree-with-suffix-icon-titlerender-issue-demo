TypeScript React AntDesign File Tree — icon + titleRender 布局问题 Demo
========================================================================

演示 antd `Tree` 在**右侧 suffix** 场景下，同时开启 `showIcon`（`treeData.icon`）与 `titleRender` 时出现的**节点错位**问题。

本仓库**故意保留问题代码**，用于复现与对照，不作为推荐写法。

## 快速开始

```bash
pnpm install
pnpm start
```

## 复现条件

本 Demo 同时使用了：

- `showIcon` + `treeData.icon`：节点标题左侧的文件夹/文件图标
- `titleRender`：自定义标题，用 `Flex` + `width: 100%` + `space-between` 把 suffix 顶到最右
- `blockNode`：节点占满整行宽度

## 现象

展开树后可见：

- 左侧 `icon` 单独占一行
- `titleRender` 内容另起一行
- 两者上下错位，无法在同一行对齐

## 原因

antd 并未禁止 `icon` 与 `titleRender` 同时使用，但二者是**两个独立渲染槽位**，默认不在同一行 flex 容器内。

右侧 suffix 布局需要 `titleRender` 返回**块级**容器（如 `Flex`、`div` 且 `width: 100%`），才能把 suffix 推到行尾。块级 title 会独占一行，与左侧 `icon` 发生换行错位。

antd 维护者在相关 issue 中的说明：

> title 包在 `div` 等 block 元素里会换行，跑到 icon 下面；应让 title 保持 inline。

参考：

- [ant-design#44218 — Tree node title wraps under icon](https://github.com/ant-design/ant-design/issues/44218)
- [ant-design#51242 — Tree 显示 icon 后未对齐](https://github.com/ant-design/ant-design/issues/51242)

## 结论

**带右侧 suffix、需整行 `space-between` 对齐时，不适合拆成 `icon` + `titleRender`。**

| 场景 | 是否合适 |
|---|---|
| title 简单（纯文本/inline），无右侧对齐 suffix | `icon` + `titleRender` 可用 |
| 需右侧 suffix 顶到行尾 | 不推荐 `icon` + `titleRender` |

## 推荐做法

把左侧 icon 也放进 `titleRender`，一行自控：

```
[左侧 icon] [文件名] ········· [右侧 suffix]
```

- 关闭 `showIcon`
- `treeData.title` 保留纯字符串（如 `node.name`）
- `titleRender` 内用 flex 统一排布 icon、文件名、suffix

## 本 Demo 代码要点（问题写法）

- `toTreeData` 为每个节点设置 `icon`
- `Tree` 开启 `showIcon` 与 `titleRender={renderNodeTitle}`
- `renderNodeTitle` 使用全宽 `Flex` 渲染右侧 suffix
