按下和释放的默认防抖均为 **3 ms**。已保存的自定义值优先。如需改为 3 ms，请在 DYA Studio 的 Advanced Settings 中将 `debounce / ms` 设为 3 并保存。

---

# 防抖时间调整

**更新时间：2026/12/22**

防抖默认值为 **3 ms**，可在 **1–20 ms** 范围内调整。**数值越小，按键响应延迟越低，但对键盘轴体的机械性能要求越高**：如果轴体回弹或触点不稳定，过小的防抖值容易出现双击、连击或断触，需要适当调大；如果轴体品质较好，可以尝试 1–3 ms。修改后会掉电保存，并自动同步到左右两半。

### 按键调整（L1 层）

- 按住层 1 切换键 `&mo 1`；
- 在 L1 层，基础层底行 **Ctrl** 位置（左起第 2 个键）为 `Debounce -`，每按一次减 1 ms；
- 基础层底行 **Win** 位置（左起第 3 个键）为 `Debounce +`，每按一次加 1 ms；
- 到达 1 ms 或 20 ms 后不再变化。DYA Studio 键位编辑器的“其他/Misc”分类中也能看到 `Debounce -` 和 `Debounce +`。

### 通过 DYA Studio 调整

1. 刷入包含本功能的固件并连接键盘（USB 或蓝牙）。
2. 打开 DYA Studio，进入左侧 **Settings** 页面。
3. 在 Power Management 下方点击展开 **Advanced Settings**。
4. 点击 `debounce` 分组展开，修改 `ms` 的数值（1–20）；输入后先写入运行内存。
5. 点击 `debounce` 分组右上角的 **Save** 保存到键盘 flash；**Discard** 撤销未保存修改，**Reset** 恢复默认 3 ms。
6. 如果列表为空，点击 Advanced Settings 右上角的 **Reload**；如果仍看不到 `debounce`，请确认已刷入最新固件（固件需注册 `debounce` 自定义子系统）。

> `debounce` 分组中可以切换 Central / Peripheral 来源；修改 Central 或使用按键会自动同步到另一侧，单独修改 Peripheral 只影响副手半边。

DYA Studio 使用网址：https://studio.dya.cormoran.works/

---

- [中文](README.md)
- [English](README_EN.md)

# 更新列表

- 2026/12/8
  1. 左右两个从键盘的 OLED 屏幕由动画改为静态图片，降低功耗。
  2. 支持 DYA Studio（当前为 v0.3 系列）。

- 2026/3/6
  1. 全部模型都有修改，绘制了2各版本的手托
  2. 修复了旋钮失效的问题
  3. 修改了防抖时间，如果用的轴体性能号可以缩减防抖时间。如果用的轴体品质一半，可以拉长防抖时间。
  
- 2024/12/21
  
- 2024/10/24
  1. 修改供电模式，功耗降低。
  2. 修正RGB供电自动关闭的功能。

> 如果您的键盘于10月24日之前更新，请更新最新的固件。
> 
---
# 联系我

如需3D打印的模型文件或者键盘有任何异常和故障，请联系380465425@qq.com

# Sofle键位图

<img src="keymap-drawer/eyelash_sofle.svg" >
