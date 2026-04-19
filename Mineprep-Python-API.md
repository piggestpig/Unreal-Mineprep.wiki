> [!NOTE]
> Mineprep Python API是**实验性功能**  
> 最新版快照只会编译Windows版本，Mac和Linux要等大版本更新

# 快速入门

勾选“Python工具提示”，会显示每个可交互控件的Python接口

<img width="500" height="302" alt="image" src="https://github.com/user-attachments/assets/7612c177-ee5d-4d9e-bd99-129a95851467" />

把引擎底部的命令行切换为Python模式，输入代码，即可运行

<img width="611" height="26" alt="image" src="https://github.com/user-attachments/assets/ee45270f-b503-4512-a972-9a8b0cf28c1e" />

<br>
<br>

> 由于我的命名习惯很差...插件面板的内部名称有中文和emoji  
> 之后会添加别名，用纯英文优雅地调用函数  
> 目前输入unreal.mineprep.panel()，不带参数，会打印出所有可交互控件的名称，然后就能复制黏贴了↓

<img width="600" height="283" alt="image" src="https://github.com/user-attachments/assets/d653c774-b5a8-4aca-ae39-13176663f2d9" />

<sub> *尽管Mineprep API是为python设计的，你也可以搜索并使用同名蓝图函数 </sub>

# 类型与函数

## class unreal.mineprep
· Mineprep Python API 的核心部分
```py
###########################################
# 公开的函数，用于编写python脚本操作插件面板 #
###########################################

def panel(name: str = "") -> MineprepAPIHandle
    """获取插件面板指定控件的包装器，之后用于读写值
    参数：
        name：要获取的控件原名或别名，留空则打印所有控件名
    返回：
        MineprepAPIHandle: 其中self.target是目标控件
    """

def toolbar(name: str = "") -> MineprepAPIHandle
    """触发指定工具栏按钮
    参数：
        name：要获取的工具栏按钮原名或别名，留空则打印所有按钮名
    返回：
        MineprepAPIHandle: 目前没有其他用途
    """

def hotkey(function_name: str) -> bool
    """调用“Mineprep自定义快捷键”中的同名函数
    参数：
        function_name: 要调用的函数名称
    返回：
        bool: 表示是否找到函数
    """

################################################
# 内部函数，通常由程序自动调用，或者仅用于插件开发 #
################################################

def set_editor_ui_scale(scale: float) -> float
    """设置编辑器UI缩放"""

def get_widget_text_under_mouse() -> Tuple[str, str]
    """获取鼠标指针下的文本和Tooltip"""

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

def gather_property_names(blueprint_object: UObject) -> Tuple[List[str], List[str], List[str]]
    """收集公开的蓝图变量和函数名，返回三个数组：类型、Key、SourceString"""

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
```

## class unreal.MineprepAPIHandle

· 插件对象包装器，用于获取控件并读写值

```py
# 成员变量
handle_name: str
target: UObject
```

```py
# 成员函数
def trigger(trigger_name: str = "") -> bool
    """触发指定控件，目前相当于click(-1)
    参数：
        trigger_name：触发事件的名称，目前没有实际用途
    返回：
        bool：是否成功触发
    """

def click(index: int = -1) -> bool
    """模拟点击指定控件
    参数：
        index：-1表示左键，0中键，1右键，2双击
    返回：
        bool：此控件是否支持点击
    """

def get(property_name: str = "") -> str
    """获取控件当前值
    参数：
        property_name：通常留空，选项框可以填id或all
    返回：
        str：当前值。选项框get("id")会返回索引，get("all")会返回所有选项的数组
    """

def set_string(value: str = "") -> bool
    """用字符串设置控件的值
    参数：
        value：要设置的字符串值
    返回：
        bool：此控件是否能解析字符串类型
    """

def set_value(value: float = 0.0) -> bool
    """用小数设置控件的值
    参数：
        value：要设置的数值
    返回：
        bool：此控件是否能解析小数类型
    """

def select(index: int = 0) -> bool
    """选择索引，或者用整数设置控件的值
    参数：
        index：要选择的索引，负数表示从后往前
    返回：
        bool：此控件是否能解析整数类型
    """
```

使用示例：
```py
import unreal

slider = unreal.mineprep.panel("插件设置子面板.➖UI界面缩放滑条")
ui_scale = float(slider.get())
new_scale = ui_scale + 0.05
slider.set_value(new_scale)

unreal.SystemLibrary.print_string(None, f"UI界面缩放从{ui_scale}增大至{new_scale}")
```
