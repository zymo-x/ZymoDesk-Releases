# Zono 0.22 · Windows 桌面分区

把常用图标放进几块玻璃面板，给壁纸留出空间。你可以单独调整每块面板，也可以让颜色跟随壁纸。

**[下载安装版 EXE](https://github.com/zymo-x/ZymoDesk-Releases/releases/download/v0.22/Zono-0.22-Setup-x64.exe)**　·　[下载免安装版 ZIP](https://github.com/zymo-x/ZymoDesk-Releases/releases/download/v0.22/Zono-0.22-win-x64.zip)　·　[版本记录](https://github.com/zymo-x/ZymoDesk-Releases/releases)　·　[问题与建议](https://github.com/zymo-x/ZymoDesk-Releases/issues)

适用于 Windows x64，需要 .NET Framework 4.8。制作人 **zymo-x**。

> ZymoDesk 已更名为 Zono，版本号从 0.1 重新开始。0.22 是早期版本。[旧版 ZymoDesk v1.0](https://github.com/zymo-x/ZymoDesk-Releases/releases/tag/v1.0) 仍可下载。

## 选哪个下载包？

| 下载包 | 如何使用 |
| --- | --- |
| **安装版** `Zono-0.22-Setup-x64.exe` | 双击安装，完成后从开始菜单打开 Zono。推荐日常使用。 |
| **免安装版** `Zono-0.22-win-x64.zip` | 完整解压到固定文件夹，双击 `Zono.exe`。两种版本使用同一份主程序。 |

程序尚未签名，Windows 可能显示「未知发布者」。请核对下方校验值。GitHub 自动生成的 Source code 压缩包仅含本仓库的说明和截图。

## 第一次使用

1. 打开「图标管理」→「总目录」，勾选图标，拖到左侧面板。也可以选「自动分类」，确认建议后批量移动。
2. 打开「规划面板」，在空白处拖出新面板。拖动面板内部移动，拖边缘缩放，对齐时相应边缘会亮起。按 **F1** 或点左上角的 **?** 可重看教程。
3. 点「完成规划」，在「面板外观」选择一块面板，调整圆角、通透度和边缘光。最后点「保存设置」。

### 让面板跟随壁纸

「自适应」在本机按面板所在位置取色，自动切换文字明暗。为保持文字清晰，实际通透度有时会低于目标值。Wallpaper Engine 使用项目预览图，不跟随动画逐帧变色。

![面板外观和自适应配色示例](Zono-0.22-adapt.png)

### 整理图标

按 **Ctrl** 多选、**Shift** 连选，或用 **Ctrl+A** 选中全部搜索结果。进入单个面板并清空搜索后可拖动排序。自动分类默认只勾选未分组的建议，无法判断的项目留在原处。

![图标管理总目录及多选示例](Zono-0.22-library.png)

## 更新与退出

- **从旧版 Zono 更新**　保存设置，在托盘选择「退出本次分区」，再运行安装包。同目录下的旧版 Zono 会被覆盖，个人配置保留。
- **从 ZymoDesk 迁移**　先在旧版托盘菜单选择「还原桌面并关闭自启」。Zono 不会卸载 ZymoDesk。首次启动且没有 Zono 配置时，会尝试复制旧布局。
- **切回原桌面**　双击托盘图标。右键删除面板会把图标移回「未分组」，原文件仍在。导入的快捷方式按路径引用，请保留原文件。
- **反馈问题**　在「关于与反馈」中打开 [GitHub Issues](https://github.com/zymo-x/ZymoDesk-Releases/issues/new)。反馈内容公开可见，请遮挡个人路径和隐私信息。

<details>
<summary>校验下载文件 · SHA-256</summary>

```text
0364ff93e345b3a4297810b1ee1c4e43b03b216ed01bef632623e4d21c23763b  Zono-0.22-Setup-x64.exe
542d2520bd5acb83c3b9856695f7a9c5fd005dd5f9930a5666d93545f94ef62c  Zono-0.22-win-x64.zip
```

</details>
