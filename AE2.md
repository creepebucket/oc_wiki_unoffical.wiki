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

<style>
  .custom-box {
    padding: 12px 16px;
    margin: 16px 0;
    border-radius: 6px;
    border-left: 4px solid;
  }
  .warning-box {
    background-color: rgba(231, 76, 60, 0.1);
    border-color: #e74c3c;
  }
  .info-box {
    background-color: rgba(52, 152, 219, 0.1);
    border-color: #3498db;
  }
  .tip-box {
    background-color: rgba(46, 204, 113, 0.1);
    border-color: #2ecc71;
  }
  .box-title {
    display: flex;
    align-items: center;
    font-weight: 600;
    margin-bottom: 8px;
  }
  .box-title svg {
    margin-right: 8px;
  }
</style>

<!-- 警告框 -->
<div class="custom-box warning-box">
  <div class="box-title">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="#e74c3c">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/>
    </svg>
    <span style="color:#e74c3c">严重警告</span>
  </div>
  <p>在大型网络中使用无过滤查询将导致<strong>内存溢出崩溃</strong>！</p>
  <p><strong>解决方案：</strong>始终通过 <code>filter</code> 分页查询（如 <code>{size = {min=1}}</code> 过滤空物品）。</p>
</div>

<!-- 信息框 -->
<div class="custom-box info-box">
  <div class="box-title">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="#3498db">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z"/>
    </svg>
    <span style="color:#3498db">重要信息</span>
  </div>
  <p>此函数返回的 <code>Craftable</code> 对象用于发起合成请求。</p>
  <p>实际使用示例：<code>local craftable = component.me_controller.getCraftables()[1]</code></p>
</div>

<!-- 提示框 -->
<div class="custom-box tip-box">
  <div class="box-title">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="#2ecc71">
      <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
    </svg>
    <span style="color:#2ecc71">最佳实践</span>
  </div>
  <p>使用 <code>getCpus()</code> 监控空闲CPU资源，可优化合成任务分配。</p>
  <p>推荐搭配条件过滤：<code>component.me_controller.getCpus({busy = false})</code></p>
</div>