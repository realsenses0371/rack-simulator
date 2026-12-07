# 弱电机柜模拟安装

单文件 Web 应用，拖拽设备到机柜进行模拟安装，导出 PNG 图片。最多可同时平铺 6 个机柜，各自独立安装、独立缩放查看。

## 技术栈

- 纯 HTML + CSS + JS，单文件 `index.html`
- HTML5 Drag & Drop API
- html2canvas (CDN) 导出图片
- 无框架、无构建工具、零依赖运行

## 文件结构

```
index.html   — 完整应用（样式 + 逻辑）
README.md    — 项目说明
CLAUDE.md    — 开发指南
```

## 数据模型

```js
state = {
  racks: [{ id, name, height, devices: [{ id, name, uPos, uSize, color }] }],
  nextRackId, nextDeviceId,
  uHeight,        // 每 U 像素高度（随窗口高度与缩放变化）
  rackW,          // 机柜卡片宽度（随缩放变化）
  zoom,           // 整体缩放 0.4 ~ 1.6
  editing,        // { rackId, devId }
  hover,          // { rackId, u, size } 拖放槽位高亮
}
```

## 代码结构

| 区域 | 说明 |
|------|------|
| `MAX_RACKS` | 同时显示机柜上限（6） |
| `BASE_RACK_W` / `ZOOM_MIN` / `ZOOM_MAX` / `ZOOM_STEP` | 缩放基准宽 340px、40%~160%、步进 10% |
| `RACK_SPECS` | 机柜真实尺寸：24U=1255mm / 32U=1610mm / 42U=2055mm |
| `getMmFromFloor(uPos, rackHeight)` | U 位距地面毫米高度（1U=44.45mm） |
| `getRack` / `locateDevice` / `findDevice` / `totalDevices` | 状态查询工具 |
| `measureLayout()` | 单行平铺布局：100% 时最高机柜占满可视高度，缩放整体改变 `uHeight` 与 `rackW` |
| `measureCardOverhead()` | 实测卡片除机柜本体外的高度，校正后重复一次渲染 |
| `renderAll()` | 重建全部机柜卡片 + 总览统计 + 右侧列表 |
| `buildRackCard(rack)` | 单个机柜卡片：改名输入 / 移除 / 独立高度按钮 / 已用统计 / 机柜本体 |
| `railsHTML(rack, side)` | 左轨 U 号 + 右轨 mm 标尺；U 高太小时按 2/3/4 间隔标数 |
| `buildDeviceBlock(rack, dev)` | 设备块，按像素高度动态调字号与按钮（<14px 紧凑、<20px 不显示箭头） |
| `redrawRackBodies()` | 只重绘设备块（保留输入焦点） |
| `canPlace(rack, uPos, uSize, excludeId)` | 边界 + 不重叠检查 |
| `findNearestFreePos` / `findNearestPos` | 就近可用空位搜索 |
| `moveDevice(rack, dev, direction)` | 上下移动（带连锁推移） |
| `addDevice(rackId, uPos, uSize)` | 新增设备并打开编辑弹窗 |
| `addRack` / `removeRack` / `setRackHeight` / `renameRack` | 机柜增删改（高度变更会提示移除超范围设备） |
| `setupPalette()` | 左侧设备面板：HTML5 dragstart + 手机端点选 |
| `setupGridEvents()` | 委托 dragover/dragleave/drop、删除、上下移、双击编辑、手机点击放置 |
| `setupDeviceDrag()` | 设备块鼠标拖动，可跨机柜移动（`rackBodyAt` 命中目标机柜） |
| `setupCopyMode()` | 复制模式事件（复制按钮起手、指针移动预览、点击/拖动放置） |
| `startCopyMode` / `endCopyMode` | 进入/退出复制模式（半透明预览 + 底部提示条 + 已粘贴计数） |
| `pasteOne()` | 提示条「粘贴一个」/ 回车：自动找最近空位粘贴，当前柜满了自动换下一个柜 |
| `updateCopyPasteBtn()` | 没有空位时把「粘贴一个」按钮置灰 |
| `updateCopyPreview` / `placeCopy` | 预览吸附最近空位 / 生成副本（可连续放置） |
| `setupToolbar()` | 添加机柜、缩放按钮、Ctrl+滚轮缩放 |
| `setupPan()` | 空白处按住拖动左右平移 |
| `setZoom(z)` / `updateZoomUI()` | 整体缩放（0.4~1.6，双击百分比复位） |
| `updateRackStats` / `updateSummary` | 单柜与总览统计 |
| `renderDeviceList()` | 右侧已安装设备列表（按机柜分组，含复制入口） |
| `openEditModal` / `confirmModal` / `deleteFromModal` | 设备编辑弹窗 |
| `planData()` / `planSignature()` | 生成方案快照（机柜名、高度、设备名/位置/尺寸/颜色、缩放）/ 内容指纹 |
| `normalizePlan(raw)` | 校验外部方案数据（本机存档与导入文件共用），丢弃非法与重叠设备、超过 6 柜截断 |
| `applyPlan(plan)` | 用方案替换当前内容，重新分配内部 id |
| `loadSavedPlan()` | 读取 `localStorage` 存档，损坏则返回 null 回退为空方案 |
| `saveNow(manual)` / `scheduleSave()` | 立即保存 / 变更后 600ms 防抖保存（内容未变则跳过写盘） |
| `updateSaveHint()` | 右侧「保存」状态提示（已保存时间 / 保存中 / 失败原因） |
| `savePlanFile()` / `importPlanFile(file)` | 导出方案 JSON 文件 / 导入方案文件（确认后替换当前内容） |
| `setupSave()` | Ctrl+⌘+S 保存、导入 input 事件、关页/切后台前落盘 |
| `exportImage()` | html2canvas 导出 PNG（导出整个机柜区，文件名含机柜数与日期） |

## 设备面板

- 预设尺寸：1U, 2U, 3U, 4U, 6U, 8U
- 快速预设类型：交换机/配线架/理线器/服务器/防火墙/路由器/UPS/显示器/空白面板
- 12 种颜色可选

## 交互

**多机柜（≤6 个）：**
- 顶部「＋ 添加机柜」新增（默认 42U，可改名、可单独切换 24/32/42U、可移除）
- 所有机柜在同一行平铺，超出宽度时左右滑动（滚轮 / Shift+滚轮 / 空白处按住拖动 / 触屏滑动）
- 每个机柜各自独立的设备列表与统计，设备可在机柜间拖动迁移、复制
- 顶部「− 100% ＋」整体缩放：同时缩放卡片宽度与每 U 高度，Ctrl/⌘+滚轮也可以，双击百分比复位 100%，最小 40% 可一眼看全 6 个机柜

**桌面端：**
- 左侧面板拖拽设备 → 中间任一国柜松开放置
- 设备块上鼠标按住可拖拽移动位置（4px 阈值防误触，带半透明克隆体，可跨机柜）
- 悬停设备块显示 ▲▼ 箭头、复制图标和 × 删除按钮
- 点击设备块打开编辑弹窗（名称/颜色/预设）
- 右侧面板：总览统计 / 按机柜分组的设备列表 / 导出

**手机端（≤768px）：**
- 设备面板变为水平滚动条
- 点击设备卡片选中（高亮） → 点击机柜目标位置放置
- 机柜区可左右滑动切换机柜，设置面板移至底部并默认折叠
- 页头缩放按钮同样可用

**复制已放置的设备：**
- 入口：悬停设备块右上角「复制」图标 / 右侧设备列表右侧「复制」图标 / 编辑弹窗「复制设备」
- 三种放法：① 点一下复制图标，再点机柜里的目标位置粘贴；② 提示条上的「粘贴一个」按钮（不用瞄准，自动放到最近空位，当前柜满了自动换下一个柜）；③ 按住复制图标直接拖到目标位置松手
- 桌面端复制模式下按回车 = 粘贴一个
- 进入复制模式后显示半透明预览，自动吸附到最近的可放空位（可放到其它机柜）
- 粘贴后**不会退出**复制模式，可以一直粘贴，提示条显示「已粘贴 N 个」；机柜都放满时「粘贴一个」按钮自动变灰
- 兜底：pointerup 丢失时 click 也会补一次粘贴（400ms 去重，不会一次放两个）
- 副本沿用原设备的名称、颜色、尺寸
- 退出：Esc、提示条「取消」、清空全部、切换机柜高度、从左侧拖入新设备

**保存：**
- 自动保存：任何修改（设备增删改、机柜增删改、缩放）后约 0.6 秒写入 `localStorage['rack-simulator:plan:v2']`，刷新 / 关页 / 切后台都不会丢
- 打开页面时若有存档直接恢复（含缩放比例），右侧提示「已恢复上次编辑 · 时间」；存档损坏或格式不对则回退为单个空机柜
- 右侧「保存」区：`导出方案` 下载 `机柜方案_YYYYMMDD_HHMM.json`，`导入方案` 选择文件后确认替换（非法文件会拒绝，最多 6 个机柜）
- 快捷键 Ctrl/⌘ + S 立即保存；浏览器禁用本机存储或空间不足时提示改用「导出方案」
- 方案文件格式：`{ app, version, savedAt, zoom, racks: [{ name, height, devices: [{ name, uPos, uSize, color }] }] }`

## 机柜尺寸

| 高度 | 安装区 (1U=44.45mm) | 总高（含底座/顶框） |
|------|---------------------|---------------------|
| 24U | 1067mm | 1255mm |
| 32U | 1422mm | 1610mm |
| 42U | 1867mm | 2055mm |

## 部署

GitHub Pages: `realsenses0371.github.io/rack-simulator/`

更新后推送即自动部署：

```
git add index.html && git commit -m "描述改动" && git push
```
