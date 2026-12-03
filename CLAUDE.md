# 弱电机柜模拟安装

单文件 Web 应用，拖拽设备到机柜进行模拟安装，导出 PNG 图片。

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

## 代码结构

| 区域 | 说明 |
|------|------|
| `state` | 全局状态：rackHeight / uHeight / devices[] / nextId |
| `RACK_SPECS` | 机柜真实尺寸映射：24U=1255mm / 32U=1610mm / 42U=2055mm |
| `getMmFromFloor(uPos, rackHeight)` | 计算 U 位距地面毫米高度（1U=44.45mm） |
| `renderRack()` | 渲染机柜，左轨 U 号 + 右轨 mm 标尺，设置 innerHTML 后遍历 devices 添加设备块 |
| `renderDeviceBlock(dev)` | 渲染单个设备块，动态计算字号/按钮大小（支持 1-8U） |
| `canPlaceDevice(uPos, uSize, excludeId)` | 检查位置是否可用（边界 + 不重叠） |
| `findNearestPos(dev, dir)` | 向上/下搜索最近可用空位（可跨设备） |
| `moveDeviceUp/Down(id)` | 上下移动设备 |
| `updateSlotHighlights()` | 拖拽时高亮 U 槽位 |
| `exportImage()` | html2canvas 导出 PNG，文件名含 U 数和 mm |
| `openEditModal(id)` | 打开设备编辑弹窗（名称/颜色/预设） |
| `clearSelection()` | 清除手机端设备选中状态 |
| `_selectedSize` / `_dragStarted` | 手机端选中尺寸 / 拖拽标记 |
| `setupDeviceDrag()` | 设备块鼠标拖拽移动（mousedown/move/up，带克隆体） |
| `_dragState` | 设备拖拽状态：{ dev, startY, offsetY, clone, isDragging, block } |
| `setupCopyMode()` | 复制模式事件绑定（复制按钮 / 指针移动 / 点击放置 / 滚动重算） |
| `startCopyMode(dev)` / `endCopyMode()` | 进入 / 退出复制模式：半透明预览块 + 底部提示条 |
| `updateCopyPreview(x, y)` | 按指针位置计算并摆放预览块（吸附最近空位，放不下显示红色虚线） |
| `findNearestFreePos(uPos, uSize)` | 从目标 U 位向上/下搜索最近可放空位 |
| `placeCopy(uPos)` | 按源设备名称/颜色/尺寸生成副本并渲染（保持复制模式可连续放置） |
| `copyDevice(id)` / `copyFromModal()` | 从设备块/设备列表/编辑弹窗进入复制模式 |
| `isInsideRack(x, y)` | 命中测试判断指针是否真的在机柜可视区域内（兼容移动端裁切） |
| `_copyState` | 复制状态：{ dev, ghost, target, lastX, lastY, downX, downY, downInRack, moved, gestureType, downOnCopy } |
| `_copyCount` | 本轮复制模式已放置的副本数（提示条显示「已放置 N 个」） |
| `recalcUHeight()` | 动态计算每 U 像素高度，确保机柜适配视口 |

## 设备面板

- 预设尺寸：1U, 2U, 3U, 4U, 6U, 8U
- 快速预设类型：交换机/配线架/理线器/服务器/防火墙/路由器/UPS/显示器/空白面板
- 12 种颜色可选

## 交互

**桌面端：**
- 左侧面板拖拽设备 → 中间机柜区松开放置
- 设备块上鼠标按住可拖拽移动位置（4px 阈值防误触，带半透明克隆体）
- 悬停设备块显示 ▲▼ 箭头和 × 删除按钮
- 点击设备块打开编辑弹窗（名称/颜色/预设）
- 右侧面板：切换机柜高度（24U/32U/42U）/ 统计 / 设备列表 / 导出

**手机端（≤768px）：**
- 设备面板变为水平滚动条
- 点击设备卡片选中（高亮） → 点击机柜目标位置放置
- 再次点击已选中卡片或点空白处取消选中
- 设置面板移至底部，点击标题栏折叠/展开（默认折叠）
- 布局紧凑，触控区域加大

**复制已放置的设备（桌面端 + 手机端）：**
- 入口：悬停设备块右上角「复制」图标 / 右侧设备列表右侧「复制」图标 / 双击设备块在弹窗中点「复制设备」
- 两种放法：① 按住复制图标直接拖到目标位置松手；② 点一下图标，再点机柜里的目标位置
- 进入复制模式后，鼠标移动或手指在机柜上移动会显示半透明预览，自动吸附到最近的可放空位
- 放置后保持复制模式，可连续放置多个相同设备，提示条显示「已放置 N 个」
- 副本沿用原设备的名称、颜色、尺寸（无需重新命名）
- 退出：Esc、提示条「取消」、清空全部、切换机柜高度、从左侧拖入新设备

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
