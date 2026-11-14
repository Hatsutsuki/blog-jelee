---
tags: [Tutorial]
---

# 修改 Photoshop CC 2018 启动界面

本文介绍如何替换 Adobe Photoshop CC 2018 的启动界面图片。操作前请确保已准备好 **moeen** 工具（用于编辑 `.dat` 资源文件）以及符合要求的图片。

---

## 1. 资源文件路径

Photoshop 的启动界面资源位于安装目录下的 `Resources` 文件夹：`C:\Program Files\Adobe\Adobe Photoshop CC 2018\Resources`

其中包含两个资源文件：

- **`PSIconsHighRes.dat`** – 高分辨率资源（启动界面通常在此）
- **`PSIconsLowRes.dat`** – 低分辨率资源

---

## 2. 使用 moeen 工具

1. **以管理员身份运行** `moeen`（确保有权限修改 `Program Files` 下的文件）。
2. 点击 **“打开”** 按钮，选择对应分辨率的 `.dat` 文件：
   - 高分辨率：`PSIconsHighRes.dat`
   - 低分辨率：`PSIconsLowRes.dat`
3. 加载完成后，在文件列表中找到启动界面的 PNG 文件：
   - **高分辨率位置**：`1292.png`
   - **低分辨率位置**：`1449.png`

---

## 3. 准备替换的图片

- **格式要求**：保存为 **PNG-24** 格式（推荐使用“储存为 Web 所用格式”，快捷键 `Alt+Shift+Ctrl+S`；直接保存为 PNG 通常也可行）。
- **透明度**：图片可以包含透明背景。
- **预留区域**：图片左侧会用于显示启动时的文字信息（如版本号、加载状态）。建议在 Photoshop 启动时截图，观察文字覆盖的区域，避免重要内容被遮挡。

---

## 4. 替换图片

1. 在 moeen 的界面中，**双击空白区域**（或点击“打开图片”按钮）选择你准备好的 PNG 文件。
2. 点击 **“替换”** 按钮，完成替换。

---

## 注意事项

- 操作前建议备份原始的 `.dat` 文件。
- 替换后可能需要重启 Photoshop 才能看到效果。
- 若启动界面未变化，请确认选择了正确的分辨率文件及对应的 PNG 索引。

> By [【教程】如何修改Photoshop CC 2018版本的启动界面？](https://www.bilibili.com/video/BV1Ys411g7Me/)