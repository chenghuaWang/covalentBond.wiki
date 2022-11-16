![banner](https://user-images.githubusercontent.com/68260701/201114464-107ebb14-1d06-4e78-beae-4c450f660c53.png)

欢迎访问 共价键 的中文维基

# 什么是 “共价键”？

“共价键” 是一个 我们设计的 **数据中间件** 的命名，这个数据中间件是 2022-2023 秋季的系统设计开发大作业，由七牛命题。

数据中台(数据中间件) 是一个连接着前端和后端之间的一个中间角色。其目的是为了进一步解耦前端和后端(虽然，但是，解耦两个物体实际上会造成第三方物体的耦合的，连接关系是不变的)，进而更加方便两端的人员快速的开发和实现一些需求。

我们的数据中间件建设依赖于如下的限制：
1. 只有关系型数据库可以接入。
2. 我们最终的目标只提供 SQL型数据库接入，但是留出快速编写的接口给 MonGo 等数据库以便后期二次开发。

计算图和流是我们整个框架的基础，我们认为在处理多个远程连接的任务上，不论是在数据的获取和处理阶段，图都能做到如下的优点：
1. 图数据结构可以很好的管理异步节点之间的关系，以期待获得更好的性能。
2. 图可以很好的拆分操作符，我们只需要提供几个基础的元操作符，用户就可以使用这些操作符进行很多自由的组合来扩大表示范围。

# 如何快速的定义一个图任务

**在一个 Lua 文件里我们会帮你定义好 ThisGraph 这个类，你只需要直接用就行了。在一个 Lua 文件里也就只能存在一个 ThisGraph 类的实体。** 我们会帮你初始化 Lua 的运行堆栈，所以你不需要 `require('libCB')`，当然，多 require 一次也是无所谓的。我们的 Lua 文件在运行时会内嵌在 C++ 运行时中进行直接互相交互，这意味着两个运行时是同事存在的，所以图的执行并不是如 tf、torch 一类框架这样显示指定的，Lua 脚本只是一种与 C++ runtime 进行交互的手段。

下面的 Lua 代码创建了一张最简单的计算图：把 两个 MySQL 算子传递给一个 Combine 算子。

```lua
node_vd_1 = ThisGraph:createVirtualDeviceNode(0);
node_vd_2 = ThisGraph:createVirtualDeviceNode(0);
node_vd_1:addQuery("SELECT * FROM runoob_tbl;");
node_vd_2:addQuery("SELECT * FROM runoob_tbl_2;");

node_vd_combine = ThisGraph:createCombineNode({"PrimaryKey1", "PrimaryKey2"});
node_vd_1:PointTo(cb.F.refNode(node_vd_combine));
node_vd_2:PointTo(cb.F.refNode(node_vd_combine));

function myCombineOp(baseOpPtr, primaryKeys)
    local inputs = baseOpPtr.io.I; -- vector.
    local output = baseOpPtr.io.O; -- virtual table.
    -- this program is a default behavior of combine operation.
    if #inputs ~= #primaryKeys then
        print("[ CB engine Error ] when execute Cb.Op.CombineOp. #inputs ~= #primaryKeys");
        return;
    end
    -- some logic to combine tables.
end

node_vd_combine.overrideFunc(myCombineOp);
```

# 感谢所有的开发者

<a href="https://github.com/chenghuaWang/covalentBond/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=chenghuaWang/covalentBond" />
</a>

Made with [contrib.rocks](https://contrib.rocks).