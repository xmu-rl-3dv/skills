# 布局模板

SVG幻灯片的详细布局规范和模板说明。

## 目录

- [封面幻灯片](#封面幻灯片)
- [内容幻灯片](#内容幻灯片)
- [图表幻灯片](#图表幻灯片)

## 通用布局规范

### 画布尺寸
- 宽高比：16:9
- 推荐尺寸：1920×1080像素
- ViewBox：`0 0 1920 1080`

### 基础网格

```
┌─────────────────────────────────────────────────────────┐
│ 顶部标题栏 (0, 0, 1920, 120)                              │  高度120px
│ 背景：深蓝色 #1F3863                                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 内容区域                                                 │
│   左边距: 120px                                          │
│   右边距: 120px                                          │
│   可用宽度: 1680px                                       │
│   可用高度: 880px                                        │
│                                                         │
│                                                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
  底部留白: 80px
```

### 边距系统
- 顶部：120px（标题栏高度）
- 左侧：120px
- 右侧：120px
- 底部：80px
- 内容区域：1680×880px

## 封面幻灯片

### 布局类型 A：居中式

```svg
<!-- 结构示意 -->
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 顶部标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>

  <!-- 主标题 - 垂直居中 -->
  <text x="960" y="440" text-anchor="middle"
        font-size="72" font-weight="bold" fill="#1F3863">
    项目标题
  </text>

  <!-- 副标题 -->
  <text x="960" y="520" text-anchor="middle"
        font-size="36" fill="#333333">
    副标题或单位名称
  </text>

  <!-- 汇报人信息 -->
  <text x="960" y="640" text-anchor="middle"
        font-size="28" fill="#666666">
    汇报人：XXX
  </text>

  <!-- 日期 -->
  <text x="960" y="700" text-anchor="middle"
        font-size="24" fill="#999999">
    2024年XX月XX日
  </text>
</svg>
```

**元素规格**：
- 主标题：72-96px，粗体，深蓝色，水平居中
- 副标题：36-42px，常规，深灰色，水平居中
- 汇报人：28-32px，常规，中灰色
- 日期：24-28px，常规，浅灰色
- 垂直间距：主标题到副标题 80px，其他元素间距 60-80px

### 布局类型 B：左对齐式

```svg
<!-- 左对齐布局 -->
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 顶部标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>

  <!-- 左侧内容块 -->
  <g transform="translate(240, 320)">
    <!-- 主标题 -->
    <text x="0" y="0" font-size="72" font-weight="bold" fill="#1F3863">
      项目标题
    </text>

    <!-- 副标题 -->
    <text x="0" y="100" font-size="36" fill="#333333">
      副标题或单位名称
    </text>

    <!-- 装饰线 -->
    <line x1="0" y1="160" x2="400" y2="160"
          stroke="#1F3863" stroke-width="4"/>

    <!-- 汇报人 -->
    <text x="0" y="240" font-size="28" fill="#666666">
      汇报人：XXX
    </text>

    <!-- 日期 -->
    <text x="0" y="300" font-size="24" fill="#999999">
      2024年XX月XX日
    </text>
  </g>

  <!-- 可选：右侧装饰图形或logo -->
</svg>
```

**元素规格**：
- 左边距：240px
- 主标题：72-96px，粗体
- 垂直间距：标题间100px，装饰线到文字80px
- 装饰线：宽度300-400px，粗细4px

### 布局类型 C：全蓝背景式

```svg
<!-- 全蓝背景 -->
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 全屏深蓝背景 -->
  <rect x="0" y="0" width="1920" height="1080" fill="#1F3863"/>

  <!-- 白色文字居中 -->
  <text x="960" y="440" text-anchor="middle"
        font-size="84" font-weight="bold" fill="#FFFFFF">
    项目标题
  </text>

  <text x="960" y="540" text-anchor="middle"
        font-size="42" fill="#E8E8E8">
    副标题或单位名称
  </text>

  <line x1="760" y1="600" x2="1160" y2="600"
        stroke="#FFFFFF" stroke-width="2" opacity="0.6"/>

  <text x="960" y="680" text-anchor="middle"
        font-size="32" fill="#CCCCCC">
    汇报人：XXX
  </text>

  <text x="960" y="740" text-anchor="middle"
        font-size="28" fill="#AAAAAA">
    2024年XX月XX日
  </text>
</svg>
```

**元素规格**：
- 背景：纯深蓝色 (#1F3863)
- 所有文字：白色或浅色系
- 主标题：84-96px，纯白
- 装饰线：白色，半透明 (opacity: 0.6)

## 内容幻灯片

### 布局类型 A：标题+要点列表

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    幻灯片标题
  </text>

  <!-- 内容区域 -->
  <g transform="translate(240, 220)">
    <!-- 要点1 -->
    <circle cx="0" cy="0" r="8" fill="#1F3863"/>
    <text x="40" y="8" font-size="28" fill="#000000">
      第一个要点的内容描述
    </text>

    <!-- 要点2 -->
    <circle cx="0" cy="80" r="8" fill="#1F3863"/>
    <text x="40" y="88" font-size="28" fill="#000000">
      第二个要点的内容描述
    </text>

    <!-- 要点3 -->
    <circle cx="0" cy="160" r="8" fill="#1F3863"/>
    <text x="40" y="168" font-size="28" fill="#000000">
      第三个要点的内容描述
    </text>

    <!-- 更多要点... -->
  </g>
</svg>
```

**元素规格**：
- 标题栏：高120px，深蓝色背景，白色文字
- 标题文字：48-56px，粗体，左对齐（距左边120px）
- 内容起始：距顶部220px
- 项目符号：圆形，半径8px，深蓝色
- 要点文字：28px，黑色，距符号40px
- 要点间距：80px

### 布局类型 B：双栏式

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    幻灯片标题
  </text>

  <!-- 左栏 -->
  <g transform="translate(120, 220)">
    <!-- 小标题 -->
    <text x="0" y="0" font-size="36" font-weight="600" fill="#1F3863">
      左侧主题
    </text>

    <!-- 内容 -->
    <text x="0" y="60" font-size="24" fill="#000000">
      <tspan x="0" dy="0">内容第一行</tspan>
      <tspan x="0" dy="40">内容第二行</tspan>
      <tspan x="0" dy="40">内容第三行</tspan>
    </text>
  </g>

  <!-- 中间分隔线 -->
  <line x1="960" y1="200" x2="960" y2="960"
        stroke="#E0E0E0" stroke-width="2"/>

  <!-- 右栏 -->
  <g transform="translate(1020, 220)">
    <!-- 小标题 -->
    <text x="0" y="0" font-size="36" font-weight="600" fill="#1F3863">
      右侧主题
    </text>

    <!-- 内容 -->
    <text x="0" y="60" font-size="24" fill="#000000">
      <tspan x="0" dy="0">内容第一行</tspan>
      <tspan x="0" dy="40">内容第二行</tspan>
      <tspan x="0" dy="40">内容第三行</tspan>
    </text>
  </g>
</svg>
```

**元素规格**：
- 左栏：x=120，宽度780px
- 右栏：x=1020，宽度780px
- 分隔线：居中（x=960），浅灰色
- 小标题：36px，半粗体，深蓝色
- 正文：24px，行距40px

### 布局类型 C：标题+段落文字

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    幻灯片标题
  </text>

  <!-- 内容文字块 -->
  <text x="240" y="280" font-size="26" fill="#000000"
        style="line-height: 1.6;">
    <tspan x="240" dy="0">这是段落的第一行文字，描述重要内容和关键信息。</tspan>
    <tspan x="240" dy="50">第二行继续描述，保持适当的行间距确保可读性。</tspan>
    <tspan x="240" dy="50">第三行补充说明，文字不宜过多以免影响视觉效果。</tspan>
  </text>

  <!-- 第二段（可选） -->
  <text x="240" y="520" font-size="26" fill="#000000">
    <tspan x="240" dy="0">另一段落的内容，与上一段保持足够间距。</tspan>
    <tspan x="240" dy="50">继续补充相关信息。</tspan>
  </text>

  <!-- 重点框（可选） -->
  <rect x="240" y="720" width="1440" height="160"
        fill="#F0F4F8" stroke="#1F3863" stroke-width="3" rx="8"/>
  <text x="280" y="780" font-size="28" font-weight="600" fill="#1F3863">
    核心结论或重点提示
  </text>
  <text x="280" y="840" font-size="24" fill="#333333">
    简短的总结性文字
  </text>
</svg>
```

**元素规格**：
- 段落文字：26-28px，行距50px（约1.6倍）
- 左右边距：240px和240px
- 段落间距：120px
- 重点框：浅蓝灰背景，深蓝边框，圆角8px

## 图表幻灯片

### 布局类型 A：柱状图

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    数据标题
  </text>

  <!-- 图表区域 -->
  <g transform="translate(240, 240)">
    <!-- Y轴 -->
    <line x1="0" y1="0" x2="0" y2="600"
          stroke="#333333" stroke-width="2"/>

    <!-- X轴 -->
    <line x1="0" y1="600" x2="1200" y2="600"
          stroke="#333333" stroke-width="2"/>

    <!-- 柱子1 -->
    <rect x="100" y="200" width="150" height="400"
          fill="#1F3863"/>
    <text x="175" y="630" text-anchor="middle"
          font-size="24" fill="#333333">
      类别1
    </text>
    <text x="175" y="180" text-anchor="middle"
          font-size="24" font-weight="600" fill="#1F3863">
      75%
    </text>

    <!-- 柱子2 -->
    <rect x="350" y="300" width="150" height="300"
          fill="#4A90E2"/>
    <text x="425" y="630" text-anchor="middle"
          font-size="24" fill="#333333">
      类别2
    </text>
    <text x="425" y="280" text-anchor="middle"
          font-size="24" font-weight="600" fill="#4A90E2">
      60%
    </text>

    <!-- 更多柱子... -->

    <!-- Y轴标签 -->
    <text x="-20" y="15" text-anchor="end"
          font-size="22" fill="#666666">
      100%
    </text>
    <text x="-20" y="315" text-anchor="end"
          font-size="22" fill="#666666">
      50%
    </text>
    <text x="-20" y="615" text-anchor="end"
          font-size="22" fill="#666666">
      0%
    </text>
  </g>
</svg>
```

**元素规格**：
- 图表区域：从 (240, 240) 开始
- 柱子宽度：120-180px
- 柱子间距：80-120px
- 数值标签：24px，粗体，与柱子同色
- 类别标签：24px，深灰色
- 坐标轴：2px粗，深灰色

### 布局类型 B：折线图

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    趋势分析
  </text>

  <!-- 图表区域 -->
  <g transform="translate(240, 240)">
    <!-- 网格线（可选） -->
    <line x1="0" y1="150" x2="1200" y2="150"
          stroke="#E0E0E0" stroke-width="1" stroke-dasharray="5,5"/>
    <line x1="0" y1="300" x2="1200" y2="300"
          stroke="#E0E0E0" stroke-width="1" stroke-dasharray="5,5"/>
    <line x1="0" y1="450" x2="1200" y2="450"
          stroke="#E0E0E0" stroke-width="1" stroke-dasharray="5,5"/>

    <!-- 坐标轴 -->
    <line x1="0" y1="0" x2="0" y2="600"
          stroke="#333333" stroke-width="2"/>
    <line x1="0" y1="600" x2="1200" y2="600"
          stroke="#333333" stroke-width="2"/>

    <!-- 折线 -->
    <polyline points="0,500 240,400 480,350 720,280 960,200 1200,150"
              fill="none" stroke="#1F3863" stroke-width="4"/>

    <!-- 数据点 -->
    <circle cx="0" cy="500" r="8" fill="#1F3863"/>
    <circle cx="240" cy="400" r="8" fill="#1F3863"/>
    <circle cx="480" cy="350" r="8" fill="#1F3863"/>
    <circle cx="720" cy="280" r="8" fill="#1F3863"/>
    <circle cx="960" cy="200" r="8" fill="#1F3863"/>
    <circle cx="1200" cy="150" r="8" fill="#1F3863"/>

    <!-- X轴标签 -->
    <text x="0" y="640" text-anchor="middle" font-size="22" fill="#666666">
      Q1
    </text>
    <text x="240" y="640" text-anchor="middle" font-size="22" fill="#666666">
      Q2
    </text>
    <!-- 更多标签... -->
  </g>
</svg>
```

**元素规格**：
- 折线粗细：3-4px
- 数据点：圆形，半径6-8px
- 网格线：浅灰色，虚线（可选）
- 标签：22-24px

### 布局类型 C：饼图

```svg
<svg viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
  <!-- 标题栏 -->
  <rect x="0" y="0" width="1920" height="120" fill="#1F3863"/>
  <text x="120" y="75" font-size="48" font-weight="bold" fill="#FFFFFF">
    占比分析
  </text>

  <!-- 饼图 -->
  <g transform="translate(600, 540)">
    <!-- 各扇形（使用path绘制） -->
    <!-- 扇形1: 40% -->
    <path d="M 0,-300 A 300,300 0 0,1 216,208 L 0,0 Z"
          fill="#1F3863"/>

    <!-- 扇形2: 30% -->
    <path d="M 216,208 A 300,300 0 0,1 -108,279 L 0,0 Z"
          fill="#4A90E2"/>

    <!-- 扇形3: 20% -->
    <path d="M -108,279 A 300,300 0 0,1 -279,-108 L 0,0 Z"
          fill="#7FB3D5"/>

    <!-- 扇形4: 10% -->
    <path d="M -279,-108 A 300,300 0 0,1 0,-300 L 0,0 Z"
          fill="#B8D4E8"/>

    <!-- 百分比标签 -->
    <text x="0" y="-200" text-anchor="middle"
          font-size="32" font-weight="bold" fill="#FFFFFF">
      40%
    </text>
  </g>

  <!-- 图例 -->
  <g transform="translate(1100, 360)">
    <!-- 图例项1 -->
    <rect x="0" y="0" width="40" height="40" fill="#1F3863"/>
    <text x="60" y="28" font-size="26" fill="#333333">
      类别1 - 40%
    </text>

    <!-- 图例项2 -->
    <rect x="0" y="80" width="40" height="40" fill="#4A90E2"/>
    <text x="60" y="108" font-size="26" fill="#333333">
      类别2 - 30%
    </text>

    <!-- 图例项3 -->
    <rect x="0" y="160" width="40" height="40" fill="#7FB3D5"/>
    <text x="60" y="188" font-size="26" fill="#333333">
      类别3 - 20%
    </text>

    <!-- 图例项4 -->
    <rect x="0" y="240" width="40" height="40" fill="#B8D4E8"/>
    <text x="60" y="268" font-size="26" fill="#333333">
      类别4 - 10%
    </text>
  </g>
</svg>
```

**元素规格**：
- 饼图半径：280-320px
- 饼图位置：左侧，x=600左右
- 图例位置：右侧，x=1100左右
- 图例色块：40×40px
- 图例文字：26px，距色块60px
- 百分比标签：在扇形内或外侧

## 响应式考虑

虽然SVG是固定尺寸，但应考虑：

1. **文字大小**：确保在不同显示设备上可读
2. **线条粗细**：不小于2px以确保可见性
3. **点击区域**：如果交互，确保触摸目标足够大
4. **导出尺寸**：考虑导出为PDF或PNG时的清晰度

## 布局选择指南

**封面幻灯片**：
- 居中式：适合标题简短的情况
- 左对齐式：适合标题较长或需要视觉平衡
- 全蓝背景：适合需要强烈视觉冲击力的场合

**内容幻灯片**：
- 要点列表：3-5个并列要点
- 双栏式：对比或并列的两个主题
- 段落式：需要详细说明的内容（控制字数）

**图表幻灯片**：
- 柱状图：对比不同类别的数值
- 折线图：展示趋势和变化
- 饼图：展示占比和构成

## 实现注意事项

1. **文字换行**：SVG的text元素不自动换行，使用tspan手动分行
2. **中文支持**：确保指定支持中文的字体
3. **坐标计算**：仔细计算元素位置，使用transform简化定位
4. **代码组织**：使用<g>标签组织相关元素
5. **可维护性**：添加注释标注各部分功能
6. **样式定义**：可使用<style>标签统一定义样式
7. **图表数据**：根据实际数据动态计算图表元素位置和大小
