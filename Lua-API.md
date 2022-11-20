# Lua API

你可以使用 Lua API 轻松的构建连接不同数据库的计算图操作。我们使用 Lua 的 Table 提供了四个命名空间: `Cb, F, Data, Op`，其中，`F, Data, Op` 属于 `Cb` 命名空间。

## `Cb`

namespace Cb. 

All other namespaces, functions, classes, enumerates, etc belongs to covalent bound lib is in `Cb` namespace.

### `F`

namespace.

Including all global functions.

### `Op`

namespace.

Including all global Op's default behaviors.

### `Data`

namespace.

Including the basic datatype of covalent bound lib.

## `Cb.F`

### Cb.F.makeShapeFull(row, col)

@param: row int32_t

@param: col int32_t

@return: cbShape<2>(row, col)

@ownership: CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

### Cb.F.makeShapeCol(col)

@param: col int32_t

@return: cbShape<2>(1, col)

@ownership: CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

### Cb.F.makeShapeRow(row)

@param: row int32_t

@return: cbShape<2>(row, 1)

@ownership: CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

## `Cb.Op`

## `Cb.Data`