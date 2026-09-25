Mineprep继承了MCprep的许多核心功能，如下所示

![image](https://github.com/user-attachments/assets/5d17b55b-fb10-4d88-a522-dd07193489b1)

借助Mineprep Python API，能像Blender一样快速创建UI界面和属性集，进而开发模组

```py
import unreal
import mineprep

class MyProps(mineprep.PropertyGroup):
  a: int
  b: float = (0, {'UIMin': 0, 'UIMax': 1})
  c: str = "Hello, Mineprep!"
  d: unreal.Object

props = MyProps()

class MyMod(mineprep.Mod):
    def draw(self, context):
        layout = self.layout
        layout.text("这是一行文字")

        row = layout.row()
        row.text("并排文字1")
        row.text("并排文字2")

        layout.prop(props, "a", "整数")
        layout.prop(props, "b", "小数")
        layout.prop(props, "c", "字符串")
        layout.prop(props, "d", "对象")

        layout.button("打印字符串", on_clicked=lambda: print(props.c))

MyMod()
```