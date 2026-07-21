# DESIGN.md

Voice Reader MVP 设计规范，基于 GEO V2.0 设计系统精简而来。

## 设计目标

- 极简、干净、无装饰
- 信息层级清晰：输入 → 翻译 → 朗读
- 单文件 HTML，无外部图标/字体依赖
- 桌面与移动端均可使用

## 色彩 Token

```css
:root {
  --canvas: #f7f9fa;
  --surface: #ffffff;
  --surface-muted: #f2f5f5;
  --ink: #172126;
  --muted: #758086;
  --muted-weak: #98a1a5;
  --border: #e4e9e9;
  --border-strong: #cfd9d9;
  --accent: #087f7b;
  --accent-strong: #056c68;
  --accent-soft: #e2f2f0;
  --danger: #bc4339;
  --shadow-soft: 0 16px 36px rgba(26, 45, 48, .06),
                 0 2px 5px rgba(26, 45, 48, .035);
}
```

## 字体

- 中文：`"PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif`
- 字号：标题 18px，正文 14px，辅助 12px
- 行高：正文 1.6，标题 1.3

## 间距与圆角

- 间距：8px / 12px / 16px / 20px / 24px
- 圆角：8px（按钮/输入框），12px（卡片/弹窗）
- 卡片阴影：仅弹窗使用 `--shadow-soft`

## 组件

### 按钮
- 主按钮：`--accent` 背景，白色文字，8px 圆角
- 次按钮：白色背景，`--border` 边框，灰色文字
- 图标按钮：36x36，无边框或细边框

### 输入框
- 白色背景，`--border` 边框
- focus：`--accent` 边框 + 浅色 outline

### 卡片
- 白色背景，`--border` 边框，8px 圆角
- 不堆叠阴影，不漂浮装饰

## 禁止

- 不使用渐变、玻璃拟态、发光、emoji
- 不使用大面积状态色背景
- 不使用动画装饰，动效只用于状态变化（≤ 200ms）

## 响应式

- 桌面：最大宽度 720px，居中
- 移动：全宽，输入框和按钮可换行
- 最小可点击区域 44px
