# Asset Index

## Illustrations (`/illustrations/`)

| 文件名 | 用途 | 尺寸 |
|---|---|---|
| `theater-stage.svg` | 注册票根头图, 开幕场景 | 600×300 |
| `silhouette-blur.svg` | 陌生人剪影 | 200×280 |
| `rehearse-mascot.svg` | Rehearse 吉祥物 (大) | 200×200 |
| `rehearse-mascot-sm.svg` | Rehearse 吉祥物 (小, 导航/徽章用) | 48×48 |

> 当前状态: 占位条目, 实际 SVG 还未导入. 用到时先在 `/illustrations/` 下放文件, 再回来登记到表格.

## Icons (`/icons/`)

统一规范: **24×24, stroke 2px, 颜色用 `currentColor`**.

| 文件名 | 用途 |
|---|---|
| `coffee.svg` | 咖啡馆场景 |
| `bar.svg` | 酒馆场景 |
| `bell.svg` | 按铃·开演 |
| `ticket.svg` | 票根 |

## Brand (`src/assets/brand/`)

| 文件名 | 用途 |
|---|---|
| `rehearse-logo.svg` | 主 logo 横版 (图标 + 字标), 浅底 |
| `rehearse-logo-dark.svg` | 主 logo 横版, 深底 |
| `rehearse-logo-stacked.svg` | 竖版 (图标 + 字标 + slogan), README 头图 |
| `rehearse-logo-stacked-dark.svg` | 竖版, 深底 |
| `rehearse-mark.svg` | 图标 (favicon / 导航 / 票根) |
| `rehearse-mark-mono.svg` | 单色图标 (印刷 / 单色场景) |
| `rehearse-wordmark.svg` | 纯字标 |

> 全部为矢量 SVG. 字标由 Fredoka SemiBold 转曲, 不依赖字体文件. 配色取自 `.design/tokens.css`.
> 图形含义: 金色帷幕 (剧场) + 聚光灯下的笑脸 (低压力练习). 深底用 `-dark` 版本, 避免字标看不清.

## 使用规则

- 引用插画用 `<img src="/assets/illustrations/xxx.svg" alt="" />`
- 引用图标用内联 SVG 或 `<Icon name="xxx" />` 组件 (待实现)
- ❌ 禁止用 emoji 替代品牌图标
- ❌ 禁止用 `lucide-react` 默认图标当品牌图标 (功能性图标可以)

## 新增物料 checklist

1. 命名: `kebab-case.svg`
2. SVG 内不写死颜色 (用 `currentColor`) 或用 token 色值
3. 上面表格登记一行
4. 单独 commit, message 形如: `assets: 加 ticket.svg / coffee.svg`
