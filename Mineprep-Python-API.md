> [!NOTE]
> 当前API版本为1.0，且仍在开发中，未来可能会有变动

# 快速入门

## 命令行

把引擎底部的命令行切换为Python模式，输入代码，按回车即可运行。

![image](https://github.com/user-attachments/assets/f7ee531f-c2ef-431b-9ddd-83c756d59ed5)

在引擎启动时，会自动执行import unreal和import mineprep，无需在命令行中重复导入。

另一种Python(REPL)模式只能输入**单行**代码，运行后自动在日志中打印结果。

## 输出日志

python的print()会在日志中打印信息，报错时会在日志中静默显示traceback。如果运行一段代码没反应，去看看是不是报错了↓

![image](https://github.com/user-attachments/assets/3be830a8-9578-47d6-9786-459e9ce7c5cc)


> 注：print() 实际上是被转发到引擎日志中，转发的性能较差  
> 使用unreal.log()高效打印信息  
> 使用mineprep.prints()在屏幕上显示信息  

## 访问插件面板

勾选设置中的“Python工具提示”，会显示每个可交互控件的Python接口。你可以通过代码点击按钮或读写值。

![image](https://github.com/user-attachments/assets/69834b3e-b99d-4b7b-9deb-405ec4e6f341)

直接运行`mineprep.panel()`会打印所有面板的名称

## 创建UI界面

我们模仿Blender设计了layout和PropertyGroup等语法，能够快速构建UI界面和属性集。

### mineprep.ui()

ui是最简单的函数，直接传入字符串就能运行。其中，`layout`是根面板(scrollbox)，在此基础上可以创建text、label、image、row、col、prop、button等控件。
以下是一个简单示例：
```py
mineprep.ui("""
layout.text("第1行文字")
layout.text("第2行文字")
row = layout.row()
row.text("并排文字1")
row.text("并排文字2")
""")
```

### mineprep.Mod

ui的缺点也很明显，字符串里面既没有语法高亮，也没有IDE提示。因此，我们提供了更强大的Mod类，支持和Blender高度相似的draw和self.layout写法。以下代码能创建相同的UI界面：

```py
class ExampleUI(mineprep.Mod):
    def draw(self, context):
        layout = self.layout
        layout.text("第1行文字")
        layout.text("第2行文字")
        row = layout.row()
        row.text("并排文字1")
        row.text("并排文字2")

ExampleUI()
```

### mineprep.PropertyGroup

如果需要在ui界面中显示自定义变量，可以使用 PropertyGroup类 定义属性集，实例化后使用。

- 基础写法是 `变量名: 类型`。既支持int、float等python内置类型，也支持unreal.Object、unreal.Actor这些引擎类，还可以放在list/set/dict中
- 可以在类型后面加上 `= 默认值`；任何类型都能用None表示不重载默认值
- 虚幻引擎支持给变量添加元数据，C++中的写法是UPROPERTY(meta=...)。我们用 `(默认值, {元数据字典})` 来记录元数据
- 修改类成员 `_unique_ = True` 能让属性集保持单例
- 修改类成员 `_autosave_ = True` 能把变量自动保存到硬盘上（建议在模组中使用，不要保存临时属性集）

例如：


```py
class MyProps(mineprep.PropertyGroup):
  a: int
  b: float = (0.5, {'UIMin': 0, 'UIMax': 1})
  c: str = "Hello, Mineprep!"
  d: unreal.Actor
  e: list[unreal.Object] = [None, None, None]

props = MyProps()

class PropsUI(mineprep.Mod):
    def draw(self, context):
        layout = self.layout

        layout.prop(props, "a", "整数")
        layout.prop(props, "b", "小数")
        layout.prop(props, "c", "字符串")
        layout.prop(props, "d", "对象")

        layout.button("打印字符串", on_clicked=lambda: print(props.c))
        layout.spacer(100)

        #显示整个属性集。list/set/dict不能显示在单属性视图中
        layout.prop(props)

PropsUI()
```

# 模组

mineprep.Mod不仅能用于临时界面，还能创建持久化的模组。你可以在工程文件的/Plugins/Mineprep/Content/Python/mods文件夹里找到许多例子。

- 前往 `顶部菜单栏 → MC → 模组管理器` 安装、卸载、启用、禁用模组
- 启用的模组通常也会在顶部菜单栏中注册按钮


## 单文件模组
`template.py` 是一个简洁的模板



```py
import mineprep
import unreal

# 在此填写模组相关信息，设置EnabledByDefault=True会在引擎启动时自动加载模组
# Advanced=True会被模组管理器隐藏到高级选项里，开发普通模组时不用写
# Priority影响模组加载顺序，数值越大越先加载，平时不写默认为0
mod_info = {
    "Name": mineprep.bilingual("Mod模板", "Mod Template"),
    "Description": mineprep.bilingual("面向开发者的普通mod模板", "A simple mod template for developers"),
    "Version": "1.0",
    "CreatedBy": "",
    "EnabledByDefault": False,
    "ReloadWithMineprep": True,
    "Advanced": True,
    "Priority": 0,
}


# mineprep.Mod在__init__中调用draw()构建界面；需要重绘时可绑定self.redraw到on_clicked等事件
# 如果不需要UI界面，可以重载__new__，此时 self.layout 默认为 None
class mod_template(mineprep.Mod):
    # _label_ = mineprep.bilingual('工具栏显示名称', 'Toolbar Display Name')
    # _unique_ = True  # 单例模式，多次点击工具栏只打开一个模组面板

    # def __init__(self, context=None):
    #     # 如果不是单例，可在此处实例化PropertyGroup，让每个模组面板拥有独立的属性集
    #     super().__init__(context)

    def draw(self, context):
        layout = self.layout
        layout.text(mineprep.bilingual("这是一个mod模板", "This is a mod template"))
        layout.button(mineprep.bilingual("打开Python文件", "Open Python File"),
                      on_clicked=lambda: mineprep.startfile(__file__))

    # 其他可重载函数
    # def destruct(self):
    # def on_key_down(self, key: unreal.Key):
    # def on_key_up(self, key: unreal.Key):
    # def on_mouse_wheel(self, delta: float):


# 模组管理器会调用register()来注册模组。如果是写成文件夹的大型模组，需要手动注册子模块
def register():
    mod_template.register(True)


# 写成文件夹的大型模组可在此注销子模块，参见ModManager的__init__.py
def unregister():
    mod_template.unregister()
```



## 文件夹模组


对于大型模组，建议拆分成多个文件，放在一个文件夹里。打开工程文件时，只会加载__init__.py，剩余内容等到模组启用时才会运行。这能提升引擎启动速度。例如：
```
mods/MyMod/
  __init__.py    # mod_info、register / unregister
  panel.py       # Mod面板
  props.py       # PropertyGroup
  ops.py         # 功能性函数
```

```py
# __init__.py
import mineprep

mod_info = {
    'Name': '名称',
    'Description': '简介',
    'Version': '1.0',
    'CreatedBy': '',
    'ReloadWithMineprep': True,
}

def register():
    from . import panel
    panel.MyMod.register()

def unregister():
    from . import panel
    panel.MyMod.unregister()
    import sys
    for sub in ('panel', 'ops', 'props'):
        sys.modules.pop(f'{__name__}.{sub}', None)
        globals().pop(sub, None)
```

## 模组相关API

```py
mod_info = {
    'Name': ...,                 # 模组显示名，支持本地化Text
    'Description': ...,          # 简介，支持本地化Text
    'Version': '1.0',            # 版本号
    'CreatedBy': '',             # 作者
    'EnabledByDefault': False,   # True：启动时自动注册
    'ReloadWithMineprep': True,  # mineprep.reload() 时重新加载
    'Priority': 0,               # 越大越先加载，省略则为0
    'Advanced': False,           # True：藏进模组管理器的高级选项
}
```

```py
class Mod
    _label_      # 选项卡 / 工具栏名称
    _unique_     # True：只打开一个选项卡，id为类名
    _root_       # 模板上的根控件名，默认 'Root'
    _template_   # 要复制的编辑器工具控件资产
    layout       # 根滚动框
    def draw(context=None)
        """重载此方法以创建自定义UI"""
    def redraw()
        """清空面板并重绘UI。绝不能在draw()里调用"""
    def register(open=False)
        """注册并创建/更新控件蓝图；open=True立即打开面板"""
    def unregister()
        """从RegisteredMods和工具栏菜单中移除"""
    def destruct()
        """关闭面板时调用"""
    def on_key_down(key: unreal.Key)
        """按下键盘时调用"""
    def on_key_up(key: unreal.Key)
        """松开键盘时调用"""
    def on_mouse_wheel(delta: float)
        """滚动鼠标滚轮"""
```

```py
class PropertyGroup
    _autosave_ = False    # True：实例化时load，赋值/UI界面编辑时save
    _unique_ = False      # True：单例
    _softcast_ = True     # Actor存成软对象路径（临时面板不支持硬引用）
    def save(path="")
        """把字段写到JSON"""
    def load(path="")
        """从JSON读字段"""
    def localize(source, *args, **kwargs)
        """为属性或类名注入本地化翻译（可在实例化前调用）"""
```


# API参考

mineprep提供了大量函数和语法糖，能够简单高效地操作编辑器、编写自动化脚本。

比如说——在场景中放一只僵尸：
```py
mineprep.spawn_mob("zombie")
```

以下是由AI整理的Mineprep Python API参考文档，包含了各种类、函数和方法.

其中，[mineprep.py](https://github.com/piggestpig/Unreal-Mineprep/blob/main/%E5%AE%9E%E9%AA%8C%E6%80%A7%E5%8A%9F%E8%83%BD(C%2B%2B)/Mineprep/Content/Python/mineprep.py)是顶级模块，导入或编写了各种接口。

***我们始终建议您查看[源码](https://github.com/piggestpig/Unreal-Mineprep/tree/main/%E5%AE%9E%E9%AA%8C%E6%80%A7%E5%8A%9F%E8%83%BD(C%2B%2B)/Mineprep/Content/Python)获取最新信息，因为文档可能滞后或不准确。***


<details>
<summary>展开细节</summary>

## mineprep

```py
def help()
    """打印Mineprep Python API的默认提示"""

class panel(name: str = "")
    """按名称获取插件面板控件；空名称时打印所有可用面板"""
    target
    label

    def help()
        """打印这个类的帮助信息，在实例上调用有时能得到专属信息"""

    def get(prop: type = None)
        """获取属性值，自动转换为prop类型"""

    def get_value(prop: type = None) -> float
        """获取属性值并转为浮点数"""

    def get_string(prop: type = None) -> str
        """获取属性值并转为字符串"""

    def set(value = "")
        """按值类型自动调用 set_value 或 set_string"""

    def set_string(value: str = "")
        """用字符串设置控件值"""

    def set_value(value: float = 0.0)
        """用数值设置控件值"""

    def select(index: int = 0) -> bool
        """用整数设置选项"""

    def click(index: int = -1)
        """模拟点击按钮, -1左键, 0中键, 1右键, 2双击"""

    def trigger(name: str = "")
        """触发按钮"""

class toolbar(name: str = "")
    """触发工具栏按钮"""

class hotkey(name: str = "")
    """调用自定义快捷键蓝图中的同名函数"""

class actor(name=unreal.Actor)
    """按标签/类型/回调查找单个Actor，支持 .comp/.comps/.mats 链式访问"""

    def get(prop: str)
        """获取编辑器属性"""

    def set(prop: str, value)
        """设置编辑器属性；传入int时自动匹配枚举下标"""

    def key(prop: str = "", value=None, time: int | float = None)
        """在当前时刻对指定属性打关键帧。int为帧，float为秒"""

    def rig(target=unreal.SkeletalMeshComponent, rig_class=None)
        """取骨骼网格体组件上的控制绑定"""

class actors(name=unreal.Actor)
    """按标签/类型/回调查找多个Actor，支持批量操作"""

class component(target=None)
    """单个组件句柄，支持 .mats 与 .rig()"""

    def find(actor_obj, name)
        """从单个Actor中提取符合条件的单个组件"""

    def rig(rig_class=None)
        """当前组件必须是骨骼网格体组件，返回Rig"""

class components(target=None)
    """多个组件的集合句柄"""

    def find(actor_obj, name)
        """从单个Actor中提取符合条件的所有组件列表"""

class materials(target=None)
    """材质集合句柄"""

    def find(mesh_comp, name=None)
        """从网格体组件中按名称/类型筛选材质列表"""

    def gather_materials(mesh_comps, name=None)
        """从多个网格体组件汇总材质"""

    def get_material_param(mat, name)
        """读取材质标量/向量/纹理参数值"""

    def set_material_param(mat, name, value)
        """设置材质标量/向量/纹理参数值"""

    def get(param="")
        """获取当前材质集合的参数值"""

    def set(param: str, value)
        """批量设置当前材质集合的参数值"""

class sequencer(target=None)
    """获取当前或指定关卡序列，可链式访问 .bindings/.tracks"""

class bindings(target=None)
    """关卡序列绑定集合，可继续 .tracks"""

class tracks(target=None)
    """轨道集合，可继续 .sections"""

class sections(target=None)
    """分段集合，可继续 .channels"""

class channels(target=None)
    """通道集合，可继续 .keys"""

class keys(target=None)
    """关键帧集合"""

def spawn_block(target="", loc=None, rot=None, scale=None, id: int = None) -> unreal.Actor
    """放置单个方块, 指定id时忽略target名称"""

def spawn_item(target="", loc=None, rot=None, scale=None, id: int = None) -> unreal.Actor
    """放置物品, 指定id时忽略target名称"""

def spawn_mob(target="", loc=None, rot=None, scale=None, baby=False, id: int = None) -> unreal.Actor
    """放置生物, 指定id时忽略target名称"""

def spawn_preset(target="", loc=None, rot=None, scale=None, id: int = None) -> unreal.Actor
    """放置预设素材, 指定id时忽略target名称"""

def attach(target="", loc=None, rot=None, scale=None, id: int = None) -> unreal.Actor
    """附加组件至选中项, 指定id时忽略target名称"""

def spawn_blocks(mesh=None, transforms=[unreal.Transform()], loc=(0, 0, 0), rot=(0, 0, 0)) -> unreal.Actor
    """放置多个方块为实例化静态网格体"""

def spawn_structure(source="", loc=(0, 0, 0), rot=(0, 0, 0), gpu=0, cull=0, merge=0,
                    reload=False, name="", center=None) -> list[unreal.Actor]
    """生成MC结构。source是文件路径或Blocks；gpu=1是PCG，gpu=2是Niagara；
    cull=1按类型剔除内部实心, cull=2全体实心统一剔除内部, cull=3=2+剔除AABB侧面与底面；
    merge=0关, 1长条, 2平面, 3长方体（仅完整正方体；cull优先于merge）"""
```

### mc_importer

```py
def import_block(filepath, destination_path="/Game/mc", asset_name=None,
                 max_resolution=32, reload=False, fluid_level=0) -> unreal.StaticMesh
    """从JSON模型或纹理导入方块静态网格体；支持流体高度fluid_level"""

def import_item(filepath, destination_path="/Game/mc", asset_name=None, size=100.0,
                thickness=6.25, alpha_threshold=0.5, max_resolution=32, reload=False) -> unreal.StaticMesh
    """从纹理导入物品静态网格体；已存在且reload=False时直接复用"""

def resolve_block_json_path(block_name, models_dir=None) -> Path
    """按方块名解析models目录下的JSON模型路径"""

def get_all_blocks(filter="")
    """返回models/block下现有JSON方块名。filter为正则，空字符串返回全部"""
```

### mc_utils

```py
def reload(*args)
    """重新加载mineprep及其子模块；不传参则全量重载，传入模块则只重载这些模块"""

def undo(arg: str = None)
    """函数装饰器，添加编辑器撤销功能"""

def prints(*args, duration=2.0, color=unreal.LinearColor(0, 0.66, 1, 1)) -> str
    """在屏幕上打印多行文本"""

def warn(*warnings, duration=5.0, color=unreal.LinearColor(1, 1, 0, 1))
    """在屏幕上打印多行警告文本，传入Exception将自动进行traceback"""

def throw(*errors, duration=5.0, color=unreal.LinearColor(1, 0, 0, 1))
    """在屏幕上打印多行错误文本并抛出异常"""

def panic(title, message="")
    """弹出提示框，由用户决定是否继续运行"""

def dialog(title, message="")
    """弹出对话框"""

def debug(*args)
    """启用DebugMode时在日志中打印信息"""

def world() -> unreal.World
    """获取当前编辑器或游戏世界"""

def enum(input: type | unreal.EnumBase)
    """用下标获取UE枚举类型的对应值，如enum(var)[0]"""

def cast(input, target)
    """判断输入对象是否为指定类（支持蓝图类和对象类），或输入类是否为子类"""

def uasset(input)
    """从蓝图路径或对象中获取资产"""

def uclass(input)
    """从蓝图路径、引擎内置类或对象中获取自身类"""

def bpclass(input)
    """从蓝图路径、引擎内置类或对象中获取资产类"""

def construct(cls, outer=None)
    """构造对象实例（调用蓝图的Construct方法，垃圾回收更安全）"""

def copy(source, target=None)
    """复制Actor或资产, 名称冲突时自动添加后缀, target为坐标或路径"""

def resolve_soft(path: str | unreal.SoftObjectPath)
    """解析软对象路径，返回对象或None"""

def get_hotkey_object(reload=False)
    """获取自定义快捷键对象"""

def set_actor_label(actor, label, unique=True, filter_class=unreal.Actor) -> str
    """设置Actor标签"""

def select_actors(actors=[], append=False) -> list[unreal.Actor]
    """选中场景中的Actor"""

def screenshot(size: tuple[int, int] = None, path: str = "", pos: unreal.Vector = None, lookat: unreal.Vector = None)
    """在编辑器中截取高分辨率截图"""

def askopenfilename(title="Select File", filetypes=None) -> str
    """跨平台文件选择对话框，返回选中的文件路径"""

def askdirectory(title="Select Directory") -> str
    """跨平台文件夹选择对话框"""

def asksaveasfilename(title="Save File", defaultextension="", initialfile="", filetypes=None)
    """跨平台另存为对话框"""

def startfile(folder_path)
    """跨平台打开文件夹"""

def send2trash(path, delete=False) -> str
    """将文件或文件夹移至回收站；delete=True或回收站失败时则彻底删除"""

def lazy_import(func)
    """函数装饰器，调用时才导入函数体内用到的numpy/cv2等库"""

def iscollection(obj)
    """判断对象是否为集合类型（list, tuple, set, dict等），排除字符串"""

class List(list)
    """改进版list：支持广播、numpy式下标、float当下标视为0~1比例（UV）"""

class SafeList(List)
    """安全版List：越界不报错（默认返回None），属性不存在不报错"""

def WrapList(*args)
    """按SafeBroadcast构造List或SafeList"""
```

### mc_parallel

```py
def delay(seconds=0.0)
    """函数装饰器，到期后执行原函数。@delay下一帧，@delay(0.5)为0.5秒后"""

def tick(seconds=0.0)
    """函数装饰器，反复执行且不会自动停止。@tick每帧，@tick(0.5)约每0.5秒"""

def asynctask(func=None, *, callback=None)
    """函数装饰器，可在内部使用yield（秒数）延迟执行"""

def thread(func=None, *, callback=None)
    """函数装饰器，在子线程中运行原函数。子线程禁止调用unreal.*"""

def asyncthread(func=None)
    """函数装饰器，把原函数变成可供yield from的generator（配合@asynctask）"""

class DelayRunner
    """延迟任务句柄；destroy()可在触发前取消"""

class TickRunner
    """tick句柄；不会自动结束，destroy()取消注册"""

class AsyncTaskRunner
    """asynctask句柄；destroy()可取消尚未跑完的协程"""

class ThreadRunner
    """thread句柄；destroy()只取消callback/轮询，子线程仍会跑完"""
```

### mc_prep

```py
def load_mcprep_data()
    """加载并缓存mcprep_data.json"""

def prep_texture(tex, compression=unreal.TextureCompressionSettings.TC_EDITOR_ICON) -> unreal.Texture
    """将纹理设为最近过滤并刷新，适合像素风材质"""

def colorize_material(mat, color=None)
    """设置材质实例“纹理颜色”；未指定时按mcprep去饱和色表匹配"""
```

### mc_material

```py
class ColorList(List)
    """2D [y][x] 或 1D 像素列表。赋值数字/RGB元组会存为LinearColor；float下标为UV"""

def tex_to_color(tex: unreal.Texture2D | unreal.TextureRenderTarget2D) -> ColorList
    """读取纹理或渲染目标为[y][x]的LinearColor（0~1）"""

def color_to_tex(colors, width: int = 0) -> unreal.Texture2D | None
    """由1D或2D颜色数组生成临时纹理"""
```

### mc_localization

```py
def bilingual(chinese: str, english: str)
    """双语文本"""

def localize(source: str, *args, **kwargs)
    """立刻注入本地化翻译, args对应mcvars.Languages的各语言翻译"""

def loctext(key="", source_string="")
    """获取本地化文本"""

def nsloctext(namespace="UObjectDisplayNames", key="", source_string="")
    """按命名空间获取本地化文本"""

def loctable_col(block=1, lang=None)
    """获取本地化缓存中的列"""

class tooltip(str)
    """双语工具提示预设"""
```

### mc_structure

```py
class Blocks(name="structure", cells=None)
    """MC格子容器。types()才展开成静态网格体"""

    def add(name, x, y, z, **props)
        """在(x,y,z)放入方块，可用facing/half等原版属性"""

    def remove(x, y, z)
        """删除指定格子"""

    def get(x, y, z)
        """读取格子的(name, properties)"""

    def connect_fences()
        """按相邻关系连接栅栏和玻璃板"""

    def from_file(filepath)
        """从.nbt/.schem/.mcstructure读取为Blocks"""

    def types(merge=0, center=False, reload=False)
        """展开为(静态网格体, [变换])"""

    def copy_cells()
        """复制内部稀疏格子字典"""

def parse_structure(filepath="", center=True, cull=0, packed=False, merge=0)
    """解析.nbt/.schem/.mcstructure为变换或packed数组"""

def structure_parts(name, properties=None)
    """MC blockstate → [(model_name, pitch, yaw, roll), ...]"""

def convert_to_unreal_transforms(sparse_dict, center=False, merge=0)
    """将稀疏字典转换为{方块名称: list(变换)}"""

def convert_to_packed_arrays(sparse_dict, center=False, merge=0)
    """转为PCG/Niagara用的packed数组"""

def structure_to_tex(ue_data, name="structure", fp32=True)
    """将结构数据烘焙为位置/旋转纹理"""
```

### mc_config

```py
class config
    """读取和保存Mineprep_config.txt。config['Settings']['key']读写，config()打印全部"""

    def help()
        """打印帮助信息"""

paths
    """常用路径：project/game/plugin/mineprep/blocks/blockstates/cache等"""

class wclass
    """各种控件类：button/checkbox/slider/option/textbox/prop，以及MCbutton等插件控件"""
```

### mc_sequencer

```py
def keyframe(obj, prop="", value=None, time=None) -> bool
    """为Actor或场景组件在Sequencer中打关键帧。prop为空表示变换"""

class Rig(target, rig_class=None)
    """Sequencer上的控制绑定句柄。默认FK；已有轨道保持层叠，新建为层叠"""

    def names() -> list[str]
        """列出控制器全名"""

    def set(name, value, time=None)
        """写入控制器值但不打帧"""

    def key(name, value=None, time=None)
        """打关键帧；value=None则对当前值打帧"""
```

### mc_widget

```py
def ui(script="", save_path=None, run=True)
    """创建一个新的编辑器工具控件并运行。输入名称时会自动保存到/Game/mc/mods/"""

class PropertyGroup
    """自定义属性集，需要实例化再引用成员变量"""

    def save(path="")
        """把字段写到JSON"""

    def load(path="")
        """从JSON读字段"""

    def localize(source: str, *args, **kwargs)
        """为变量或类别注入本地化翻译（可在实例化前调用）"""

class Layout(target=None, root: unreal.Name = "Root", public=False)
    """控件包装器。通用kwargs：padding / align / fill / clip / tooltip / hidden"""

    def get(prop: str)
        """获取控件属性"""

    def set(prop: str, value)
        """设置控件属性"""

    def hide(state: int | bool | unreal.SlateVisibility = True)
        """设置可见性"""

    def prop(data, property: str = None, text: str = None, on_property_changed=None, **kwargs)
        """添加细节视图；指定property则为单属性视图"""

    def text(text="", size=14, wrap=False, **kwargs)
        """添加文本"""

    def title(text="", size=14, **kwargs)
        """添加标题文本"""

    def label(text="", size=14, **kwargs)
        """添加文本（标签）"""

    def image(image=None, color=unreal.LinearColor(1, 1, 1, 1), size=unreal.Vector2D(64, 64), **kwargs)
        """添加图像"""

    def button(text="", on_clicked=None, **kwargs)
        """添加按钮"""

    def operator(text="", on_clicked=None, **kwargs)
        """添加按钮（同button）"""

    def checkbox(text="", **kwargs)
        """添加勾选框"""

    def spinbox(value=0.0, min: float = None, max: float = None, **kwargs)
        """添加旋转框"""

    def textbox(text="", hint="", **kwargs)
        """添加文本框"""

    def combo(options: list | dict = (), selected: str = None, **kwargs)
        """添加组合框"""

    def row(**kwargs)
        """添加水平框"""

    def column(**kwargs)
        """添加垂直框"""

    def col(**kwargs)
        """添加垂直框（同column）"""

    def spacer(size=unreal.Vector2D(1, 1), **kwargs)
        """添加间隔区"""

    def overlay(**kwargs)
        """添加覆层"""

    def switcher(animated=False, **kwargs)
        """添加控件切换器"""

    def scalebox(scale: float = None, **kwargs)
        """添加缩放框"""

    def sizebox(width=None, height=None, **kwargs)
        """添加尺寸框"""

    def wrapbox(inner_padding=(0, 0), **kwargs)
        """添加包裹框"""

    def scrollbox(smooth_scroll=False, horizontal=False, **kwargs)
        """添加滚动框"""

    def border(color=unreal.LinearColor(0, 0, 0, 0), on_mouse_button_down=None, **kwargs)
        """添加边界，可绑定鼠标事件。回调参数为控件自身的Layout"""

    def custom(widget, **kwargs)
        """添加自定义控件类型或实例"""

    def get_local_size() -> unreal.Vector2D
        """获取控件的本地尺寸"""

    def get_mouse_local() -> unreal.Vector2D
        """获取鼠标在控件本地坐标系中的位置"""

    def get_mouse_uv() -> unreal.Vector2D
        """获取鼠标在控件本地坐标系中的归一化坐标"""

def add_widget(root, widget, padding=unreal.Margin(3, 1, 3, 1), align=(0, 1), fill=False,
               clip=False, hidden=False, tooltip="", subclass=None)
    """添加子控件到根控件"""

def make_combo_text(item, texts=None, outer=None)
    """组合框默认条目：文本"""
```

### mc_mod

```py
class mods
    def register(mod)
        """注册单个mod"""

    def unregister(mod)
        """注销单个mod"""

    def register_all()
        """扫描mods/目录，按Priority降序注册EnabledByDefault的mod"""

    def unregister_all()
        """按加载的相反顺序注销已加载的mod"""

class Mod
    """模组基类，继承mineprep.Mod可创建自定义UI面板，self.layout默认是滚动框"""

    def draw(context=None)
        """重载此方法以创建自定义UI"""

    def redraw()
        """清空面板并重绘UI。绝不能在draw()中调用"""

    def register(open=False)
        """注册mod并创建/更新控件蓝图；open=True立即打开面板"""

    def unregister()
        """从RegisteredMods和工具栏菜单中移除本模组"""

    def destruct()
        """关闭面板时调用"""

    def on_key_down(key: unreal.Key)
        """按下键盘时调用。默认：PauseBreak打开模组文件夹"""

    def on_key_up(key: unreal.Key)
        """松开键盘时调用"""

    def on_mouse_wheel(delta: float)
        """滚动鼠标滚轮时调用"""
```

### mc_mesh

```py
def merge_skm(root: unreal.SkeletalMeshComponent, save_path: str = None, name=None,
              merge_mat=True, skm=True, sm=True, overwrite=False)
    """合并根骨骼网格体组件及其子网格体为单个骨骼网格体资产"""
```

## mcvars

共享编辑器状态。`mineprep.reload()` 不会卸载此模块。

```py
SafeBroadcast = False
DebugMode = False
PythonTooltips = False
ModsInitialized = False
RegisteredMods = {}
WidgetModMap = {}
Props = {}
Languages = ['zh-Hans', 'en', 'zh-Hant']

ActorCache = None
SpawnIDCache = None
SpawnNameCache = None
LocalizationCache = None

def help()
    """打印所有cvars"""

def reload()
    """重新加载mcvars"""
```

</details>
<br>


# 第三方Python库

Mineprep依赖引擎的OpenCV和Python Foundation Packages插件。里面有numpy、PIL、cv2等常用库。

注意：虚幻引擎会在第一次启动工程文件时**联网下载**这些库。离线时不会自动安装。

> 另外，Python Foundation Packages的简介已经很久没更新了，里面竟然还写着PyTorch，但是实际上，最近几个引擎版本都不会装PyTorch了

<br>


# C++扩展API

安装实验性功能后，可调用 `unreal.mineprep` 模块使用C++扩展函数。

只有拼尽全力无法避免的情况才值得用C++扩展API。

***我们依旧推荐您查看[源码](https://github.com/piggestpig/Unreal-Mineprep/blob/main/%E5%AE%9E%E9%AA%8C%E6%80%A7%E5%8A%9F%E8%83%BD(C%2B%2B)/Mineprep/Source/Mineprep/Public/MineprepBPLibrary.h)获取最新信息，因为文档可能滞后或不准确。***

<details>
<summary>展开细节</summary>

**class unreal.mineprep**

```py
def set_editor_ui_scale(scale: float) -> float
    """设置编辑器UI缩放。传入负数时只返回当前缩放，不修改"""

def get_widget_text_under_mouse() -> Tuple[str, str]
    """获取鼠标指针下的文本和工具提示"""

def loc_widget_text_under_mouse(new_text: str = "") -> int
    """翻译鼠标指针下的文本：NewText为空时查找本地化表并设置，不为空时直接设置"""

def set_tick_run_on_any_thread(object: UObject, run_on_any_thread: bool) -> None
    """启用Tick多线程"""

def get_material_info(track: UMovieSceneComponentMaterialTrack) -> FComponentMaterialInfo
    """辅助函数，获取材质信息"""

def clean_material(material: UMaterial) -> bool
    """清理材质节点"""

def set_project_setting(setting_name: str, value: str) -> bool
    """修改项目设置"""

def get_project_setting(setting_name: str) -> str
    """获取项目设置"""

def open_project_setting(container_name: str, category_name: str, section_name: str) -> None
    """打开项目设置栏目"""

def expose_struct_variables(structure: UUserDefinedStruct) -> bool
    """公开结构体变量的关键帧按钮"""

def gather_property_names(blueprint_object: UObject, set_enum_key: bool = False) -> Tuple[List[str], List[str], List[str]]
    """收集公开的蓝图变量和函数名，返回三个数组：类型、Key、SourceString。set_enum_key为真时写入用户枚举的本地化Namespace/Key"""

def inject_display_name(blueprint_object: UObject, property_display_map: Dict[str, str], save: bool = False, debug: bool = False) -> bool
    """为蓝图变量或函数注入DisplayName元数据，已弃用"""

def set_property_tooltip(blueprint_object: UObject, property_tooltip_map: Dict[str, str], save: bool = False, debug: bool = False) -> bool
    """为蓝图变量或函数设置工具提示，已弃用"""

def bind_niagara_param(parameter_track: UMovieSceneNiagaraParameterTrack, parameter: FNiagaraVariable, default_value_data: List[bytes]) -> None
    """设置Niagara参数轨道绑定的变量"""

def set_global_gravity(gravity: Tuple[float, float, float]) -> None
    """修改全局重力方向"""

def switch_editor_mode(mode_id: str = "EM_ScriptableToolsEditorMode") -> None
    """切换编辑器模式"""

def is_editor_mode_active(mode_id: str = "EM_Default") -> bool
    """获取某个编辑器模式是否激活"""

def activate_scriptable_tool(tool_blueprint: UBlueprint) -> bool
    """激活 Scriptable Tool 编辑器模式并启动指定的工具"""

def show_editor_notification(message: str, sub_text: str, state: EEditorNotificationState = EEditorNotificationState.None, duration: float = 3.0, use_throbber: bool = False) -> None
    """在编辑器右下角显示通知弹窗（类似烘焙进度弹窗）"""

def call_delegate(object: UObject, delegate_name: str, params: List[str]) -> bool
    """通用委托触发函数：通过反射查找并调用指定名称的多播委托"""

def draw_viewport_to_render_target(render_target: UTextureRenderTarget2D, auto_resize: bool = True, block_until_ready: bool = False) -> bool
    """将当前视口画面绘制到渲染目标"""

def draw_post_process_stage_to_render_target(render_target: UTextureRenderTarget2D, stage: EMineprepPostProcessStage, auto_resize: bool = True, block_until_ready: bool = False) -> bool
    """将当前视口在指定后期处理阶段的结果绘制到渲染目标"""

def widget_screenshot(widget: UWidget = None, path: str = "") -> str
    """截取控件（为空则截取当前顶层窗口）为PNG。成功返回保存路径，失败返回以WidgetScreenshot:开头的说明"""
```

</details>
<br>


# Mineprep Skills

将在升级至UE5.8之后更新