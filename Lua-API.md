你可以使用 Lua API 轻松的构建连接不同数据库的计算图操作。我们使用 Lua 的 Table 提供了四个命名空间: `Cb, F, Data, Op`，其中，`F, Data, Op` 属于 `Cb` 命名空间。

## `Cb`

namespace Cb. 

All other namespaces, functions, classes, enumerates, etc, which belongs to covalent bound lib is in `Cb` namespace.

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

@ownership: CPP functions bind to Lua. return is CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

[view source code, cpp](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/cbTable.hpp#L191)

[view binding place](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/luaEngine.cpp#L19)

### Cb.F.makeShapeCol(col)

@param: col int32_t

@return: cbShape<2>(1, col)

@ownership: CPP functions bind to Lua. return is CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

[view source code, cpp](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/cbTable.hpp#L177)

[view binding place](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/luaEngine.cpp#L20)

### Cb.F.makeShapeRow(row)

@param: row int32_t

@return: cbShape<2>(row, 1)

@ownership: CPP functions bind to Lua. Return is CPP Runtime. This function will return a std::shared_ptr of cbShape<2>.

[view source code, cpp](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/cbTable.hpp#L164)

[view binding place](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/src/core/server/task/luaEngine.cpp#L21)

### Cb.F.PackedCellsToVec(...)

@param Args..., KVCell

@return lua vector

@ownership: Lua native functions. Return is CPP Runtime. This function will return a std::vector<cb::cbMySQLCell>.

[view source code](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/scripts/libCB.lua#L16)

### Cb.F.PackedStringToVec(...)

@param Args..., string

@return lua vector

@ownership: Lua native functions. Return is CPP Runtime. This function will return a std::vector<std::string>.

[view source code](https://github.com/chenghuaWang/covalentBond/blob/e27629d90dd62802f9c83bafa99e1241f4f59b1d/scripts/libCB.lua#L28)

### TODO

## `Cb.Op`

### Cb.Op.CombineOp(baseOpPtr, primaryKeys, newTableName)

@param baseOpPtr The backend will pass value to it automatically.

@param primaryKeys c++ vector<string>

@param newTableName String.

@return None

@ownership: Lua native functions. 

### Cb.Op.FilterOp(baseOpPtr, primaryKeys, newTableName)

@param baseOpPtr The backend will pass value to it automatically.

@param judgeMethod lua function's ptr

@param modifyMethod lua function's ptr

@return None

@ownership: Lua native functions. 

### TODO

## `Cb.Data`

### TODO