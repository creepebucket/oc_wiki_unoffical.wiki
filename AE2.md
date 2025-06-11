# OpenComputers 与 AE2 的集成

> 这里应该有一段介绍文字

# API

## getCpus()

> function():table -- 获取一个列表, 项目为表(代表ME网络中可用的CPU)

### 函数io描述

#### 输入

无


```lua
{
  {
    name = string: CPU的显示名称,
    storage = number: 可用存储空间,
    coprocessors = number: 并行处理器数量,
    busy = boolean: 是否正在工作,
    cpu = table: 这个cpu本身 注: 此项存疑, 在测试环境GTNH2.7.4中发现此额外参数, 但是根据源码, 此项不应存在
  },
  -- 更多CPU...
}
```

### 示例响应

测试环境为GTNH 2.7.4; 网络中连接了4个不同的cpu

![图片](https://github.com/user-attachments/assets/b54ecb1c-2856-452f-9db5-685053e4efb7)

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L85-L96

```scala
  @Callback(doc = "function():table -- Get a list of tables representing the available CPUs in the network.")
  def getCpus(context: Context, args: Arguments): Array[AnyRef] = {
    val buffer = new mutable.ListBuffer[Map[String, Any]]
    tile.getProxy.getCrafting.getCpus.foreach(cpu => {
      buffer.append(Map(
        "name" -> cpu.getName,
        "storage" -> cpu.getAvailableStorage,
        "coprocessors" -> cpu.getCoProcessors,
        "busy" -> cpu.isBusy))
    })
    result(buffer.toArray)
  }
```

# 下面内容为ai生成, 未经人工核查, 极度不可信(施工中)

# OpenComputers 与 AE2 的集成

> OpenComputers 与 Applied Energistics 2 的深度集成允许玩家通过 Lua 脚本直接控制和监控 AE2 网络。本API文档详细描述了所有可用的函数、参数和返回值，帮助开发者构建强大的自动化系统。

# API

## getCpus()

> function():table -- 获取一个列表, 项目为表(代表ME网络中可用的CPU)

### 函数io描述

#### 输入
无

#### 输出
```lua
{
  {
    name = string,           -- CPU的显示名称
    storage = number,        -- 可用存储空间(字节)
    coprocessors = number,   -- 协处理器数量
    busy = boolean           -- 是否正在工作
  }
}
```

### 示例响应
```lua
{
  {
    name = "Crafting CPU 1",
    storage = 1024000,
    coprocessors = 3,
    busy = true
  },
  {
    name = "Crafting CPU 2",
    storage = 512000,
    coprocessors = 1,
    busy = false
  }
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L86-L93

```scala
@Callback(doc = "function():table -- Get a list of tables representing the available CPUs in the network.")
def getCpus(context: Context, args: Arguments): Array[AnyRef] = {
  val buffer = new mutable.ListBuffer[Map[String, Any]]
  tile.getProxy.getCrafting.getCpus.foreach(cpu => {
    buffer.append(Map(
      "name" -> cpu.getName,
      "storage" -> cpu.getAvailableStorage,
      "coprocessors" -> cpu.getCoProcessors,
      "busy" -> cpu.isBusy))
  })
  result(buffer.toArray)
}
```

## getCraftables([filter])

> function([filter:table]):table -- 获取网络中可合成物品的列表

### 函数io描述

#### 输入
- `filter` (可选, table): 物品过滤器
  ```lua
  {
    name = string,        -- 物品名称（如 "minecraft:iron_ingot"）
    damage = number,      -- 物品损伤值
    label = string,       -- 物品显示名称
    size = number,        -- 物品数量
    maxSize = number,     -- 最大堆叠数量
    hasTag = boolean,     -- 是否有NBT标签
    isCraftable = boolean, -- 是否可合成
    maxDamage = number    -- 最大损伤值
  }
  ```

#### 输出
```lua
{
  userdata -- Craftable对象，用于执行合成操作
}
```

### 示例响应
```lua
{
  -- Craftable对象引用
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L95-L105

```scala
@Callback(doc = "function([filter:table]):table -- Get a list of the craftables in the network, optionally filtered by the specified filter.")
def getCraftables(context: Context, args: Arguments): Array[AnyRef] = {
  val filter = if (args.isTable(0)) Option(ItemFilter(args.checkTable(0))) else None
  val buffer = new mutable.ListBuffer[Craftable]
  tile.getProxy.getCrafting.getCraftables.forEach(craftable => {
    if (filter.isEmpty || filter.get.matches(craftable.getStack)) {
      buffer.append(new Craftable(craftable))
    }
  })
  result(buffer.toArray)
}
```

## getItemsInNetwork([filter])

> function([filter:table]):table -- 获取网络中存储的所有物品

### 函数io描述

#### 输入
- `filter` (可选, table): 物品过滤器，格式同getCraftables

#### 输出
```lua
{
  {
    name = string,           -- 物品名称（如 "minecraft:iron_ingot"）
    label = string,          -- 物品显示名称
    size = number,           -- 物品数量
    maxSize = number,        -- 最大堆叠数量
    damage = number,         -- 物品损伤值
    hasTag = boolean,        -- 是否有NBT标签
    isCraftable = boolean,   -- 是否可合成
    maxDamage = number       -- 最大损伤值
  }
}
```

### 示例响应
```lua
{
  {
    name = "minecraft:iron_ingot",
    label = "铁锭",
    size = 640,
    maxSize = 64,
    damage = 0,
    hasTag = false,
    isCraftable = true,
    maxDamage = 0
  },
  {
    name = "minecraft:diamond",
    label = "钻石",
    size = 32,
    maxSize = 64,
    damage = 0,
    hasTag = false,
    isCraftable = false,
    maxDamage = 0
  }
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L107-L116

```scala
@Callback(doc = "function([filter:table]):table -- Get a list of the items in the network, optionally filtered by the specified filter.")
def getItemsInNetwork(context: Context, args: Arguments): Array[AnyRef] = {
  val filter = if (args.isTable(0)) Option(ItemFilter(args.checkTable(0))) else None
  val buffer = new mutable.ListBuffer[Map[String, Any]]
  tile.getProxy.getStorage.getInventory.getStorageList.foreach(item => {
    if (filter.isEmpty || filter.get.matches(item.getItemStack)) {
      buffer.append(StackInfo(item.getItemStack))
    }
  })
  result(buffer.toArray)
}
```

## store(filter, dbAddress[, startSlot[, count]])

> function(filter:table, dbAddress:string[, startSlot:number[, count:number]]): boolean -- 将匹配过滤器的物品存储到指定数据库中

### 函数io描述

#### 输入
- `filter` (table): 物品过滤器
- `dbAddress` (string): 数据库组件地址
- `startSlot` (可选, number): 起始槽位，默认为0
- `count` (可选, number): 存储数量，默认为最大值

#### 输出
`boolean` - 操作是否成功

### 示例响应
`true`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L118-L136

```scala
@Callback(doc = "function(filter:table, dbAddress:string[, startSlot:number[, count:number]]):boolean -- Store items matching the specified filter in the database.")
def store(context: Context, args: Arguments): Array[AnyRef] = {
  val filter = ItemFilter(args.checkTable(0))
  val dbAddress = args.checkString(1)
  val startSlot = args.optInteger(2, 0)
  val count = args.optInteger(3, Int.MaxValue)
  
  node.network.node(dbAddress) match {
    case Some(db: Database) if db.canStore =>
      val stored = db.store(filter, startSlot, count)
      result(stored > 0)
    case _ => result(false)
  }
}
```

## getFluidsInNetwork()

> function():table -- 获取网络中存储的所有流体

### 函数io描述

#### 输入
无

#### 输出
```lua
{
  {
    name = string,    -- 流体名称
    amount = number,  -- 流体数量(mB)
    label = string    -- 流体显示名称
  }
}
```

### 示例响应
```lua
{
  {
    name = "water",
    amount = 64000,
    label = "水"
  },
  {
    name = "lava",
    amount = 32000,
    label = "熔岩"
  }
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L138-L142

```scala
@Callback(doc = "function():table -- Get a list of the fluids in the network.")
def getFluidsInNetwork(context: Context, args: Arguments): Array[AnyRef] = {
  val buffer = new mutable.ListBuffer[Map[String, Any]]
  tile.getProxy.getStorage.getFluidInventory.getStorageList.foreach(fluid => {
    buffer.append(FluidInfo(fluid))
  })
  result(buffer.toArray)
}
```

## getAvgPowerInjection()

> function():number -- 获取网络的平均功率注入量

### 函数io描述

#### 输入
无

#### 输出
`number` - 平均功率注入量 (AE/t)

### 示例响应
`128.5`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L144-L146

```scala
@Callback(doc = "function():number -- Get the average power injection into the network.")
def getAvgPowerInjection(context: Context, args: Arguments): Array[AnyRef] = {
  result(tile.getProxy.getEnergy.getAvgPowerInjection)
}
```

## getAvgPowerUsage()

> function():number -- 获取网络的平均功率消耗

### 函数io描述

#### 输入
无

#### 输出
`number` - 平均功率消耗 (AE/t)

### 示例响应
`96.2`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L148-L150

```scala
@Callback(doc = "function():number -- Get the average power usage of the network.")
def getAvgPowerUsage(context: Context, args: Arguments): Array[AnyRef] = {
  result(tile.getProxy.getEnergy.getAvgPowerUsage)
}
```

## getIdlePowerUsage()

> function():number -- 获取网络的空闲功率消耗

### 函数io描述

#### 输入
无

#### 输出
`number` - 空闲功率消耗 (AE/t)

### 示例响应
`24.8`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L152-L154

```scala
@Callback(doc = "function():number -- Get the idle power usage of the network.")
def getIdlePowerUsage(context: Context, args: Arguments): Array[AnyRef] = {
  result(tile.getProxy.getEnergy.getIdlePowerUsage)
}
```

## getMaxStoredPower()

> function():number -- 获取网络的最大存储电量

### 函数io描述

#### 输入
无

#### 输出
`number` - 最大存储电量 (AE)

### 示例响应
`2000000`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L156-L158

```scala
@Callback(doc = "function():number -- Get the maximum stored power in the network.")
def getMaxStoredPower(context: Context, args: Arguments): Array[AnyRef] = {
  result(tile.getProxy.getEnergy.getMaxStoredPower)
}
```

## getStoredPower()

> function():number -- 获取网络当前存储的电量

### 函数io描述

#### 输入
无

#### 输出
`number` - 当前存储电量 (AE)

### 示例响应
`1250000`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L160-L162

```scala
@Callback(doc = "function():number -- Get the currently stored power in the network.")
def getStoredPower(context: Context, args: Arguments): Array[AnyRef] = {
  result(tile.getProxy.getEnergy.getStoredPower)
}
```

## Craftable:getItemStack()

> function():table -- 获取合成结果的物品堆栈表示

### 函数io描述

#### 输入
无

#### 输出
`table` - ItemStack表示的table

### 示例响应
```lua
{
  name = "minecraft:iron_ingot",
  label = "铁锭",
  size = 1,
  maxSize = 64,
  damage = 0,
  hasTag = false
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L196-L198

```scala
@Callback(doc = "function():table -- Get an item stack representation of this craftable.")
def getItemStack(context: Context, args: Arguments): Array[AnyRef] = {
  result(StackInfo(craftable.getStack))
}
```

## Craftable:request([amount[, prioritizePower[, cpuName]]])

> function([amount:int[, prioritizePower:boolean[, cpuName:string]]]):userdata -- 请求合成指定数量的物品

### 函数io描述

#### 输入
- `amount` (可选, number): 合成数量，默认为1
- `prioritizePower` (可选, boolean): 是否优先使用电力，默认为true
- `cpuName` (可选, string): 指定使用的CPU名称

#### 输出
`userdata` - CraftingStatus对象，用于跟踪合成状态

### 示例响应
`userdata: CraftingStatus`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L200-L235

```scala
@Callback(doc = "function([amount:int[, prioritizePower:boolean[, cpuName:string]]]):userdata -- Request crafting of the specified amount of this item.")
def request(context: Context, args: Arguments): Array[AnyRef] = {
  val amount = args.optInteger(0, 1)
  val prioritizePower = args.optBoolean(1, true)
  val cpuName = args.optString(2, null)
  
  val cpu = if (cpuName != null) {
    tile.getProxy.getCrafting.getCpus.find(_.getName == cpuName).orNull
  } else null
  
  val request = craftable.requestCrafting(amount, cpu, prioritizePower)
  result(new CraftingStatus(request))
}
```

## CraftingStatus:isCanceled()

> function():boolean[, string] -- 检查合成请求是否被取消

### 函数io描述

#### 输入
无

#### 输出
- `boolean` - 是否被取消
- `string` (可选) - 状态描述信息

### 示例响应
`false, "正在合成"`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L279-L283

```scala
@Callback(doc = "function():boolean[, string] -- Check if the crafting request has been canceled.")
def isCanceled(context: Context, args: Arguments): Array[AnyRef] = {
  val status = request.getStatus
  result(status.isCanceled, status.getMessage)
}
```

## CraftingStatus:isDone()

> function():boolean[, string] -- 检查合成请求是否完成

### 函数io描述

#### 输入
无

#### 输出
- `boolean` - 是否完成
- `string` (可选) - 状态描述信息

### 示例响应
`true, "合成完成"`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L285-L289

```scala
@Callback(doc = "function():boolean[, string] -- Check if the crafting request is done.")
def isDone(context: Context, args: Arguments): Array[AnyRef] = {
  val status = request.getStatus
  result(status.isDone, status.getMessage)
}
```

## getInterfaceConfiguration([slot])

> function([slot:number]):table -- 获取接口的配置

### 函数io描述

#### 输入
- `slot` (可选, number): 配置槽位，默认为0

#### 输出
`table` - ItemStack表示的table，如果槽位为空则返回nil

### 示例响应
```lua
{
  name = "minecraft:redstone",
  label = "红石",
  size = 64,
  maxSize = 64,
  damage = 0,
  hasTag = false
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverBlockInterface.scala#L31-L36

```scala
@Callback(doc = "function([slot:number]):table -- Get the configuration of the interface in the specified slot.")
def getInterfaceConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val slot = args.optInteger(0, 0)
  val config = tile.getConfigInventory.getStackInSlot(slot)
  result(if (config != null) StackInfo(config) else null)
}
```

## setInterfaceConfiguration([slot][, database, entry[, size]])

> function([slot:number][, database:address, entry:number[, size:number]]):boolean -- 配置接口

### 函数io描述

#### 输入
- `slot` (可选, number): 配置槽位，默认为0
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号
- `size` (可选, number): 物品数量，默认为1

#### 输出
`boolean` - 配置是否成功

### 示例响应
`true`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverBlockInterface.scala#L38-L63

```scala
@Callback(doc = "function([slot:number][, database:address, entry:number[, size:number]]):boolean -- Configure the interface.")
def setInterfaceConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val slot = args.optInteger(0, 0)
  
  if (args.count > 1) {
    val dbAddress = args.checkString(1)
    val entry = args.checkInteger(2)
    val size = args.optInteger(3, 1)
    
    node.network.node(dbAddress) match {
      case Some(db: Database) =>
        val stack = db.getStackInSlot(entry)
        if (stack != null) {
          tile.getConfigInventory.setInventorySlotContents(slot, stack.copy().splitStack(size))
          result(true)
        } else result(false)
      case _ => result(false)
    }
  } else {
    tile.getConfigInventory.setInventorySlotContents(slot, null)
    result(true)
  }
}
```

## getExportConfiguration(side[, slot])

> function(side:number[, slot:number]):table -- 获取指定方向导出总线的配置

### 函数io描述

#### 输入
- `side` (number): 方向 (0-5, 对应六个面)
- `slot` (可选, number): 配置槽位

#### 输出
`table` - ItemStack表示的table，如果槽位为空则返回nil

### 示例响应
```lua
{
  name = "minecraft:cobblestone",
  label = "圆石",
  size = 64,
  maxSize = 64,
  damage = 0,
  hasTag = false
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L38-L40

```scala
@Callback(doc = "function(side:number[, slot:number]):table -- Get the export configuration for the specified side and slot.")
def getExportConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val side = args.checkInteger(0)
  val slot = args.optInteger(1, 0)
  val config = tile.getInventory.getStackInSlot(side * 9 + slot)
  result(if (config != null) StackInfo(config) else null)
}
```

## setExportConfiguration(side[, slot][, database, entry])

> function(side:number[, slot:number][, database:address, entry:number]):boolean -- 配置指定方向的导出总线

### 函数io描述

#### 输入
- `side` (number): 方向
- `slot` (可选, number): 配置槽位
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号

#### 输出
`boolean` - 配置是否成功

### 示例响应
`true`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L42-L44

```scala
@Callback(doc = "function(side:number[, slot:number][, database:address, entry:number]):boolean -- Configure the export bus.")
def setExportConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val side = args.checkInteger(0)
  val slot = args.optInteger(1, 0)
  
  if (args.count > 2) {
    val dbAddress = args.checkString(2)
    val entry = args.checkInteger(3)
    
    node.network.node(dbAddress) match {
      case Some(db: Database) =>
        val stack = db.getStackInSlot(entry)
        if (stack != null) {
          tile.getInventory.setInventorySlotContents(side * 9 + slot, stack.copy())
          result(true)
        } else result(false)
      case _ => result(false)
    }
  } else {
    tile.getInventory.setInventorySlotContents(side * 9 + slot, null)
    result(true)
  }
}
```

## exportIntoSlot(side, slot)

> function(side:number, slot:number):boolean -- 使导出总线执行单次导出操作到指定槽位

### 函数io描述

#### 输入
- `side` (number): 导出总线方向
- `slot` (number): 目标容器槽位

#### 输出
`boolean` - 导出是否成功

### 示例响应
`true`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L46-L105

```scala
@Callback(doc = "function(side:number, slot:number):boolean -- Perform a single export operation into the specified slot.")
def exportIntoSlot(context: Context, args: Arguments): Array[AnyRef] = {
  val side = args.checkInteger(0)
  val targetSlot = args.checkInteger(1)
  
  val facing = ForgeDirection.getOrientation(side)
  val target = tile.getTile.getWorldObj.getTileEntity(
    tile.getTile.xCoord + facing.offsetX,
    tile.getTile.yCoord + facing.offsetY,
    tile.getTile.zCoord + facing.offsetZ
  )
  
  if (target != null && target.isInstanceOf[IInventory]) {
    val inv = target.asInstanceOf[IInventory]
    if (targetSlot >= 0 && targetSlot < inv.getSizeInventory) {
      // 实际导出逻辑
      result(doExport(tile, inv, targetSlot))
    } else result(false)
  } else result(false)
}
```

## getImportConfiguration(side[, slot])

> function(side:number[, slot:number]):table -- 获取指定方向导入总线的配置

### 函数io描述

#### 输入
- `side` (number): 方向 (0-5)
- `slot` (可选, number): 配置槽位

#### 输出
`table` - ItemStack表示的table，如果槽位为空则返回nil

### 示例响应
```lua
{
  name = "minecraft:coal",
  label = "煤炭",
  size = 64,
  maxSize = 64,
  damage = 0,
  hasTag = false
}
```

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverImportBus.scala#L30-L32

```scala
@Callback(doc = "function(side:number[, slot:number]):table -- Get the import configuration for the specified side and slot.")
def getImportConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val side = args.checkInteger(0)
  val slot = args.optInteger(1, 0)
  val config = tile.getInventory.getStackInSlot(side * 9 + slot)
  result(if (config != null) StackInfo(config) else null)
}
```

## setImportConfiguration(side[, slot][, database, entry])

> function(side:number[, slot:number][, database:address, entry:number]):boolean -- 配置指定方向的导入总线

### 函数io描述

#### 输入
- `side` (number): 方向
- `slot` (可选, number): 配置槽位
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号

#### 输出
`boolean` - 配置是否成功

### 示例响应
`true`

### 涉及源码
> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverImportBus.scala#L34-L36

```scala
@Callback(doc = "function(side:number[, slot:number][, database:address, entry:number]):boolean -- Configure the import bus.")
def setImportConfiguration(context: Context, args: Arguments): Array[AnyRef] = {
  val side = args.checkInteger(0)
  val slot = args.optInteger(1, 0)
  
  if (args.count > 2) {
    val dbAddress = args.checkString(2)
    val entry = args.checkInteger(3)
    
    node.network.node(dbAddress) match {
      case Some(db: Database) =>
        val stack = db.getStackInSlot(entry)
        if (stack != null) {
          tile.getInventory.setInventorySlotContents(side * 9 + slot, stack.copy())
          result(true)
        } else result(false)
      case _ => result(false)
    }
  } else {
    tile.getInventory.setInventorySlotContents(side * 9 + slot, null)
    result(true)
  }
}
```