# OpenComputers 与 AE2 的集成

> 这里应该有一段介绍文字
> 

# API

## getCpus()

> function():table -- 获取一个列表, 项目为表(代表ME网络中可用的CPU)
> 

### 函数io描述

### 输入

无

### 输出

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

测试环境为GTNH 2.7.4; 网络中连接了4个不同的cpu

[](https://github.com/user-attachments/assets/b54ecb1c-2856-452f-9db5-685053e4efb7)

### 涉及源码

<details>
<summary>点击查看详细源码</summary>

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L85-L96
> 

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

</details>

## getCraftables([filter])

> function([filter:table]):table -- 获取网络中可合成物品的列表
> 

### 函数io描述

### 输入

- `filter` (可选, table): 物品过滤器
    
    ```lua
    {
      name = string,        -- 物品名称（如 "minecraft:iron_ingot"）
      damage = number,      -- 物品损伤值
      label = string,       -- 物品显示名称
      size = number,        -- 物品数量
      -- 详细内容见后面涉及源码部分的完整定义
    }
    ```
    

### 输出

```lua
{
  userdata -- Craftable对象，用于执行合成操作
}

```

### 示例响应

![图片](https://github.com/user-attachments/assets/e718c5b1-6869-400a-8c4c-d4b4dbe7ad82)

### 涉及源码

<details>
<summary>点击查看详细源码</summary>

**主要逻辑** 

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L98-L106
> 

```scala
  @Callback(doc = "function([filter:table]):table -- Get a list of known item recipes. These can be used to issue crafting requests.")
  def getCraftables(context: Context, args: Arguments): Array[AnyRef] = {
    val filter = args.optTable(0, Map.empty[AnyRef, AnyRef]).collect {
      case (key: String, value: AnyRef) => (key, value)
    }
    result(allCraftables
      .collect{ case aeCraftItem if filter.isEmpty || matches(convert(aeCraftItem), filter) => new NetworkControl.Craftable(tile, aeCraftItem) }
      .toArray)
  }
```

**过滤器筛选**

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L167-L183
> 

```scala
   private def matches(stack: java.util.HashMap[String, AnyRef], filter: scala.collection.mutable.Map[String, AnyRef]): Boolean = {
    if (stack == null) return false
    filter.forall {
      case (key: String, value: AnyRef) => {
        val stack_value = stack.get(key)
        if (stack_value == null) false
        else value match {
          case number: Number => stack_value match {
            case stack_number: Number => number.intValue == stack_number.intValue
            case any => number.toString.equals(any.toString)
          }
          case any => any.toString.equals(stack_value.toString)
        }
      }
    }
  }
}
```

**table → hashmap转换**

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L65-L83
> 

```scala
  private def convert(aeItem: IAEItemStack): java.util.HashMap[String, AnyRef] = {
    def hashConvert(value: java.util.HashMap[_, _]) = {
      val hash = new java.util.HashMap[String, AnyRef]
      value.collect{ case (k:String, v:AnyRef) => hash += k -> v }
      hash
    }
    val potentialItem = aePotentialItem(aeItem)
    val result = Registry.convert(Array[AnyRef](potentialItem.getItemStack))
      .collect { case hash: java.util.HashMap[_,_] => hashConvert(hash) }
    if (result.length > 0) {
      val hash = result(0)
      // it would have been nice to put these fields in a registry convert
      // but the potential ae item needs the tile and position data
      hash.update("size", Long.box(aeItem.getStackSize))
      hash.update("isCraftable", Boolean.box(aeItem.isCraftable))
      return hash
    }
    null
  }
```

**itemStack(filter)完整定义**

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/vanilla/ConverterItemStack.scala#L20-L67
> 

```scala
object ConverterItemStack extends api.driver.Converter {
  override def convert(value: AnyRef, output: util.Map[AnyRef, AnyRef]) =
    value match {
      case stack: item.ItemStack =>
        if (Settings.get.insertIdsInConverters) {
          output += "id" -> Int.box(Item.getIdFromItem(stack.getItem))
          output += "oreNames" -> OreDictionary.getOreIDs(stack).map(OreDictionary.getOreName)
        }
        output += "damage" -> Int.box(stack.getItemDamage)
        output += "maxDamage" -> Int.box(stack.getMaxDamage)
        output += "size" -> Int.box(stack.stackSize)
        output += "maxSize" -> Int.box(stack.getMaxStackSize)
        output += "hasTag" -> Boolean.box(stack.hasTagCompound)
        output += "name" -> Item.itemRegistry.getNameForObject(stack.getItem)
        output += "label" -> stack.getDisplayName
        if (stack.hasTagCompound &&
          stack.getTagCompound.hasKey("display", NBT.TAG_COMPOUND) &&
          stack.getTagCompound.getCompoundTag("display").hasKey("Lore", NBT.TAG_LIST)) {
          output += "lore" -> stack.getTagCompound.
            getCompoundTag("display").
            getTagList("Lore", NBT.TAG_STRING).map((tag: NBTTagString) => tag.func_150285_a_()).
            mkString("\n")
        }

        val enchantments = mutable.ArrayBuffer.empty[mutable.Map[String, Any]]
        EnchantmentHelper.getEnchantments(stack).collect {
          case (id: Int, level: Int) if id >= 0 && id < Enchantment.enchantmentsList.length && Enchantment.enchantmentsList(id) != null =>
            val enchantment = Enchantment.enchantmentsList(id)
            val map = mutable.Map(
              "name" -> enchantment.getName,
              "label" -> enchantment.getTranslatedName(level),
              "level" -> level
            )
            if (Settings.get.insertIdsInConverters) {
              map += "id" -> id
            }
            enchantments += map
        }
        if (enchantments.nonEmpty) {
          output += "enchantments" -> enchantments
        }

        if (stack.hasTagCompound && Settings.get.allowItemStackNBTTags) {
          output += "tag" -> CompressedStreamTools.compress(stack.getTagCompound)
        }
      case _ =>
    }
} 
```

</details>

## getItemsInNetwork([filter])

> function([filter:table]):table -- 获取网络中存储的所有物品

*PS: 能获取可合成物品(即使其数量为0)*

**警告**: 如果你不添加过滤器参数, 尝试通过本接口获取你基地主网中存储的所有物品, 那么你的电脑内存会**爆掉**! 两条T3.5内存也不行!!

### 函数io描述

### 输入

- `filter` (可选, table): 物品过滤器，格式同getCraftables

### 输出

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
    -- 这里的输出应该是一个ItemStack, 完整定义见getCraftables()
  }
}

```

### 示例响应

![图片](https://github.com/user-attachments/assets/632a1c06-6164-4848-8020-f45e9859739b)
![图片](https://github.com/user-attachments/assets/f3f19daf-a7e7-47dc-8c23-dfc2694e5d51)

### 涉及源码

<details>
<summary>点击查看详细源码</summary>

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L108-L117  

```scala
@Callback(doc = "function([filter:table]):table -- Get a list of the stored items in the network.")
  def getItemsInNetwork(context: Context, args: Arguments): Array[AnyRef] = {
    val filter = args.optTable(0, Map.empty[AnyRef, AnyRef]).collect {
      case (key: String, value: AnyRef) => (key, value)
    }
    result(allItems
      .map(convert)
      .filter(hash => matches(hash, filter))
      .toArray)
  }
```

</details>

## getFluidsInNetwork()

> function():table -- 获取网络中存储的所有流体

**注意**: 此函数没有filter参数, 所以使用时请小心内存

### 函数io描述

### 输入

无

### 输出

```lua
{
  {
    name = string,    -- 流体名称
    amount = number,  -- 流体数量(mB)
    label = string    -- 流体显示名称
    ...这是一个FluidStack对象, 具体定义见下
  }
}

```

### 示例响应

![图片](https://github.com/user-attachments/assets/f32b63fb-f622-4e2d-ba12-268e780dee60)

### 涉及源码

<details>
<summary>点击查看详细源码</summary>

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L141-L145

```scala
  @Callback(doc = "function():table -- Get a list of the stored fluids in the network.")
  def getFluidsInNetwork(context: Context, args: Arguments): Array[AnyRef] =
    result(tile.getProxy.getStorage.getFluidInventory.getStorageList.filter(stack =>
      !Mods.ExtraCells.isAvailable || ECUtil.canSeeFluidInNetwork(stack)).
      map(_.getFluidStack).toArray)
```

**fluidStack完整定义**

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/vanilla/ConverterFluidStack.scala#L10-L26

```scala
object ConverterFluidStack extends api.driver.Converter {
  override def convert(value: scala.Any, output: util.Map[AnyRef, AnyRef]) =
    value match {
      case stack: net.minecraftforge.fluids.FluidStack =>
        if (Settings.get.insertIdsInConverters) {
          output += "id" -> Int.box(stack.getFluid.getID)
        }
        output += "amount" -> Int.box(stack.amount)
        output += "hasTag" -> Boolean.box(stack.tag != null)
        val fluid = stack.getFluid
        if (fluid != null) {
          output += "name" -> fluid.getName
          output += "label" -> fluid.getLocalizedName(stack)
        }
      case _ =>
    }
}
```

</details>

---

其他不重要API, 省略源码和示例响应

---

## getAvgPowerInjection()

> function():number -- 获取网络的平均功率注入量
> 

### 函数io描述

### 输入

无

### 输出

`number` - 平均功率注入量 (AE/t)

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L144-L146
> 

## getAvgPowerUsage()

> function():number -- 获取网络的平均功率消耗
> 

### 函数io描述

### 输入

无

### 输出

`number` - 平均功率消耗 (AE/t)

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L148-L150
> 

## getIdlePowerUsage()

> function():number -- 获取网络的空闲功率消耗
> 

### 函数io描述

### 输入

无

### 输出

`number` - 空闲功率消耗 (AE/t)

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L152-L154
> 

## getMaxStoredPower()

> function():number -- 获取网络的最大存储电量
> 

### 函数io描述

### 输入

无

### 输出

`number` - 最大存储电量 (AE)

### 示例响应

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L156-L158
> 

## getStoredPower()

> function():number -- 获取网络当前存储的电量
> 

### 函数io描述

### 输入

无

### 输出

`number` - 当前存储电量 (AE)

### 示例响应

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L160-L162
> 

## Craftable:getItemStack()

> function():table -- 获取合成结果的物品堆栈表示
> 

### 函数io描述

### 输入

无

### 输出

`table` - ItemStack表示的table

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L196-L198
> 

## Craftable:request([amount[, prioritizePower[, cpuName]]])

> function([amount:int[, prioritizePower:boolean[, cpuName:string]]]):userdata -- 请求合成指定数量的物品
> 

### 函数io描述

### 输入

- `amount` (可选, number): 合成数量，默认为1
- `prioritizePower` (可选, boolean): 是否优先使用电力，默认为true
- `cpuName` (可选, string): 指定使用的CPU名称

### 输出

`userdata` - CraftingStatus对象，用于跟踪合成状态

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L200-L235
> 

## CraftingStatus:isCanceled()

> function():boolean[, string] -- 检查合成请求是否被取消
> 

### 函数io描述

### 输入

无

### 输出

- `boolean` - 是否被取消
- `string` (可选) - 状态描述信息

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L279-L283
> 

## CraftingStatus:isDone()

> function():boolean[, string] -- 检查合成请求是否完成
> 

### 函数io描述

### 输入

无

### 输出

- `boolean` - 是否完成
- `string` (可选) - 状态描述信息

### 示例响应

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala#L285-L289
> 

## getInterfaceConfiguration([slot])

> function([slot:number]):table -- 获取接口的配置
> 

### 函数io描述

### 输入

- `slot` (可选, number): 配置槽位，默认为0

### 输出

`table` - ItemStack表示的table，如果槽位为空则返回nil

### 示例响应

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverBlockInterface.scala#L31-L36
> 

## setInterfaceConfiguration([slot][, database, entry[, size]])

> function([slot:number][, database:address, entry:number[, size:number]]):boolean -- 配置接口
> 

### 函数io描述

### 输入

- `slot` (可选, number): 配置槽位，默认为0
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号
- `size` (可选, number): 物品数量，默认为1

### 输出

`boolean` - 配置是否成功

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverBlockInterface.scala#L38-L63
> 

## getExportConfiguration(side[, slot])

> function(side:number[, slot:number]):table -- 获取指定方向导出总线的配置
> 

### 函数io描述

### 输入

- `side` (number): 方向 (0-5, 对应六个面)
- `slot` (可选, number): 配置槽位

### 输出

`table` - ItemStack表示的table，如果槽位为空则返回nil

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L38-L40
> 

## setExportConfiguration(side[, slot][, database, entry])

> function(side:number[, slot:number][, database:address, entry:number]):boolean -- 配置指定方向的导出总线
> 

### 函数io描述

### 输入

- `side` (number): 方向
- `slot` (可选, number): 配置槽位
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号

### 输出

`boolean` - 配置是否成功

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L42-L44
> 

## exportIntoSlot(side, slot)

> function(side:number, slot:number):boolean -- 使导出总线执行单次导出操作到指定槽位
> 

### 函数io描述

### 输入

- `side` (number): 导出总线方向
- `slot` (number): 目标容器槽位

### 输出

`boolean` - 导出是否成功

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverExportBus.scala#L46-L105
> 

## getImportConfiguration(side[, slot])

> function(side:number[, slot:number]):table -- 获取指定方向导入总线的配置
> 

### 函数io描述

### 输入

- `side` (number): 方向 (0-5)
- `slot` (可选, number): 配置槽位

### 输出

`table` - ItemStack表示的table，如果槽位为空则返回nil

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverImportBus.scala#L30-L32
> 

## setImportConfiguration(side[, slot][, database, entry])

> function(side:number[, slot:number][, database:address, entry:number]):boolean -- 配置指定方向的导入总线
> 

### 函数io描述

### 输入

- `side` (number): 方向
- `slot` (可选, number): 配置槽位
- `database` (可选, string): 数据库地址
- `entry` (可选, number): 数据库条目编号

### 输出

`boolean` - 配置是否成功

### 涉及源码

> https://github.com/MightyPirates/OpenComputers/blob/master-MC1.7.10/src/main/scala/li/cil/oc/integration/appeng/DriverImportBus.scala#L34-L36
> 