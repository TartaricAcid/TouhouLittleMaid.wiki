1.1.0 版本以后添加了自定义女仆模型的功能，玩家只需要通过一定方式制作资源包，在游戏内加载资源包，即可为女仆添加更多的模型样式和材质样式。

为了方便改模和使用，采用 Minecraft 基岩版 `1.10.0` JSON 文件描述的模型格式。

模型的加载是支持热重载的，你可以直接通过原版重载资源包功能对其进行热重载。

### 1. 说明

- 本说明适用于 1.1.2 版本 Touhou Little Maid 模组；
- 添加自定义模型需要对原版资源包结构有一定的了解；
- 需要对 JSON 格式有基本的认识；
- 模型制作工具推荐 [Blockbench 2.x 版本](https://blockbench.net/)，这是一个适用于 Minecraft 的方块、实体建模软件；
- 文本编辑软件推荐 Notepad++ 或 VSCode，相关文本文件均需要用 UTF-8 无 BOM 编码进行存储。

### 2. 资源包结构

为了方面理解如何制作资源包，这里直接列出资源包的结构图

```
资源包文件夹   （命名随意，最好为英文）
├─pack.mcmeta   （原版的资源包描述文件，固定名称和位置）
│
└─assets    （资源文件夹，固定名称和位置，一个资源文件夹下面可以放任意多个资源域文件夹）
    └─my_model_pack  （资源域，命名随意，只要为小写英文字符和下划线即可，切记不要和已有资源域重名）
        ├─maid_model.json   （模型包描述文件，固定名称和位置）
        │
        ├─lang   （语言文件夹，固定名称和位置）
        │    ├─en_us.lang
        │    └─zh_cn.lang
        │
        ├─models   （模型文件夹，推荐名称和位置）
        │  └─entity
        │         ├─cirno.json
        │         └─daiyousei.json
        │
        └─textures   （材质文件夹，推荐名称和位置）
            └─entity
                   ├─cirno.png
                   └─daiyousei.png
```

### 3. 模型包描述文件说明

游戏在加载资源包的过程中，会尝试读取所有资源域主目录下的 `maid_model.json` 文件，进而确定模型加载，该文件的结构如下。

本模组支持带注释的 JSON 文件，请放心使用。

```json
{
    "pack_name": "东方 Project 资源包", // 模型包包名（必须）
    "author": ["酒石酸", "琥珀酸"],     // 作者列表
    "description": ["默认材质包"],      // 模型包的描述文本
    "version": "1.0.0",               // 模型包的版本
    "date": "2019-07-14",             // 模型包的制作时间
    "model_list": [{                  // 模型列表（必须）
        // 模型所在的位置，使用完整的资源地址（必须）
        "model": "touhou_little_maid:models/entity/hakurei_reimu.json",
        // 模型所使用的材质位置，使用完整的资源地址（必须）
        "texture": "touhou_little_maid:textures/entity/hakurei_reimu.png",
        "name": "博丽灵梦",             // 模型名（必须）
        "description": ["乐园的巫女"]   // 该模型的描述文本
    }, {
        "model": "touhou_little_maid:models/entity/yakumo_ran.json",
        "texture": "touhou_little_maid:textures/entity/yakumo_ran.png",
        "name": "八云蓝",
        "description": ["隙间妖怪的式", "尾巴的设计挺不错的"]
    }]
}
```

上述案例给出了所有可用的字段，实际上只有标注`（必须）`的才是或不可缺的，其他部分可以省去。

为了图方便，你甚至可以这么写该文件：

```json
{
    "pack_name": "东方 Project 资源包", // 模型包包名（必须）
    "model_list": [{                  // 模型列表（必须）
        // 模型所在的位置，使用完整的资源地址（必须）
        "model": "touhou_little_maid:models/entity/hakurei_reimu.json",
        // 模型所使用的材质位置，使用完整的资源地址（必须）
        "texture": "touhou_little_maid:textures/entity/hakurei_reimu.png",
        "name": "博丽灵梦",             // 模型名（必须）
    }, {
        "model": "touhou_little_maid:models/entity/yakumo_ran.json",
        "texture": "touhou_little_maid:textures/entity/yakumo_ran.png",
        "name": "八云蓝",
    }]
}
```

上案例中模型的位置和材质的位置并没有固定位置要求，只需要按照原版的资源地址进行描述即可。但为了规范性考虑，推荐所有的模型文件放置在资源包资源域的 `models/entity` 文件夹下，所有的模型材质放置在资源包资源域的 `textures/entity`文件夹下。 

### 4. 模型文件说明

本模组使用基岩版 `1.10.0` JSON 文件来进行模型的加载，该文件可以通过建模软件 [Blockbench](https://blockbench.net/) 直接导出，不需要对其做任何修改。

Blockbench 3.x 版本默认启用 `1.12.0` 版本基岩版模型，请在绘制前请在 `文件 -> 转换工程`菜单中将其转换为旧版基岩版模型。

目前还不支持基岩版动画部分，后续可能会进行兼容。

[Blockbench](https://blockbench.net/) 可以直接加载基岩版的 JSON 模型，对于二次改模也提供了很大的便捷性。

![001](https://i.loli.net/2019/07/22/5d355f36336b743273.png)

![002](https://i.loli.net/2019/07/22/5d355f363250262230.png)

#### 注意事项

1. `怪物几何体名字`必须为小写的 `model`，否则无法正常加载模型；

![003](https://i.loli.net/2019/07/22/5d355f3653af951719.png)

2. 因为目前还不支持自定义动画效果，当前的动画部分属于硬编码，只需要按照如下名称命名骨骼，即可自动获得动画效果。

   **骨骼名称可以存在或者不存在，不会导致游戏崩溃**

   - 如果有名为 `head` 的骨骼，会对其会有头部旋转和上扬动画；

     ![head](.\head.gif)

     在 Beg 模式下会有头部斜歪的动画；

     ![head](.\head_beg.gif)

   - 如果有名为 `armLeft` 或 `armRight` 的骨骼，会对其会有行走的摆臂动画

     ![hand](.\hand.gif)

     持有物品的渲染、待命时手臂合拢的动画（下图仅为右侧演示）

     ![hand](.\hand2.gif)

   - 如果有名为 `legLeft` 或 `legRight` 的骨骼，会对其会有行走腿部摆动

     ![hand](.\hand.gif)

     待命时腿部分开抬起的动画

     

   - 如果有名为 `wingLeft` 或 `wingRight` 的骨骼，会对其有前后摆动的扇翅膀效果。

     - 此动画与翅膀模型的默认偏转角度无关，默认偏转角度可以随意设计；

     - 翅膀模型的初始位置有一定的要求，在**没有赋予任何旋转角度**的情况下，翅膀应该与模型背部呈 90 度角，否则赋予翅膀动画时会出现方向错误等问题。

     ![005](https://i.loli.net/2019/07/22/5d355f365bdaf43987.png)

   - 如果有名为 `ahoge` 的骨骼，在女仆**处于 Beg 状态**下会有呆毛转圈旋转的动画；

     ![ahoge](.\ahoge.gif)

   - 如果有名为 `blink` 的骨骼，则每 3 秒会有 0.25 秒的时间显示此骨骼。贴近模型头部添加极为贴近正面的平面，可以用于制作眨眼等动画效果。

   - 如果有名为 `tail` 的骨骼，则会赋予转圈的尾巴摆动效果。

     ![tail](.\tail.gif)

   - 如果有名为 `sinFloat` 或者 `cosFloat` 的骨骼，则会以其旋转点为中心，上下漂浮移动，借此可以做出实体周围漂浮物件的动画。

     ![float](.\float.gif)`sinFloat` 和 `cosFloat` 的漂浮动画频率和幅度完全一致，两者仅相位不同，这意味着你可以做出两个不同位置的漂浮物品动画。

3. 其他部分骨骼，乃至子骨骼请随意添加，具体以游戏内效果为准。

### 5. 国际化说明

作为一个面向国际化的游戏，资源包的部分内容自然也兼容国际化。

- 模型包的 `pack_name` 和 `description` 字段支持国际化；
- 模型列表的 `name` 和 `description` 字段支持国际化。

国际化的添加方式很简单，只需要书写以 `{` 开头，`}` 结尾的字符串即可，中间部分为语言文件的 Key，而后书写对应语言文件即可。

比如我们书写了如下的内容（只截取了一小段）

```json
"pack_name": "{pack.vanilla_touhou_model.name}",
"description": ["{pack.vanilla_touhou_model.desc}"]
```

而后在资源包资源域下的 `lang` 文件夹下创建 `en_us.lang` 文件，书写如下内容即可：

```properties
pack.vanilla_touhou_model.name=Vanilla Touhou Model
pack.vanilla_touhou_model.desc=Default Model Pack
```

我们只添加了英文文件，如果还想再支持中文，创建 `zh_cn.lang` 文件书写如下内容即可：

```properties
pack.vanilla_touhou_model.name=原版东方资源包
pack.vanilla_touhou_model.desc=默认的模型包
```

### 6. 其他问题

#### 1.  Z-fighting 问题

这是 OpenGL 本身的一个问题，我们在制作模型过程中使用了平面、或者是两个重合的立方体，就会出现此问题。

![004](https://i.loli.net/2019/07/22/5d355f365407238666.png)

对于平面图形导致的问题，只为其中某一面附上材质，另一面留空可以解决此问题；对于两个重合几何体，只需要微移几何体，或者对重合部分的材质进行剔除即可。

#### 2. 文件名大小写问题

Minecraft 的资源包中文件名大小写全部由资源包的 `pack.mcmeta` 文件的 `pack_format` 字段决定，如果该字段为 3，则所有内部文件名均需小写，我们也推荐使用这种方式。

#### 3. 重名和精度问题

模型骨骼部分（也就是 Blockbench 中右侧图标为文件夹图标的东西）不可以重名，即使它们分属不同的地方，否则可能会导致模型错误。但是方块（也就是 Blockbench 中右侧图标为方块图标的东西）不受影响。

基岩版的模型 Size 部分是可以为小数的，但是 Java 版本的不可以，所以在制作模型时需要注意 Size 部分，如果数值过小，可能会导致其显示出错；