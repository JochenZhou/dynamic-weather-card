# 动态天气卡片

一个支持动态天气动画的 Home Assistant 自定义卡片。

![Preview](preview.png)

## ✨ 特性

- 🎨 **精美设计**：精致的布局和排版，优雅的视觉体验。
- 🎬 **动态背景动画**：基于 HTML5 Canvas 的高性能动态天气背景（晴天光晕、夜间弯月星空、雨滴、雪花、云层飘动、浮尘等）。
- 🌡️ **细粒度天气支持**：支持区分小/中/大/暴雨、小/中/大/暴雪、轻/中/重度雾霾等多种天气状态。
- 🛠️ **可视化编辑器**：支持 Home Assistant UI 可视化编辑配置。
- 🖼️ **自定义图标**：使用 SVG 文件图标，易于替换和定制。

## 📦 安装

### HACS 安装（推荐）

1. 确保你已经安装了 [HACS](https://hacs.xyz/)
2. 进入 HACS -> Frontend
3. 点击右上角的三个点 -> **Custom repositories**
4. 输入本项目的 GitHub 仓库地址（例如 `https://github.com/JochenZhou/dynamic-weather-card`），类别选择 **Lovelace**
5. 点击 **ADD**，然后在列表中找到 "动态天气卡片" 并点击 **Download**
6. 刷新浏览器

### 手动安装

1. 下载本项目的所有文件。
2. 将 `dynamic-weather-card` 文件夹上传到你的 Home Assistant 配置目录下的 `www` 文件夹中（即 `/config/www/dynamic-weather-card`）。
3. 在 Home Assistant 中添加资源引用：
   - 进入 **配置** -> **仪表盘** -> **资源**。
   - 点击 **添加资源**。
   - URL 输入：`/local/dynamic-weather-card/dynamic-weather-card.js`
   - 资源类型选择：`JavaScript Module`。
4. 刷新浏览器。

## ⚙️ 配置

你可以在仪表盘编辑模式下，点击"添加卡片"，搜索 **动态天气卡片** 进行可视化配置。

### YAML 配置示例

```yaml
type: custom:dynamic-weather-card
entity: weather.home  # 必填，天气实体
show_current: true    # 可选，是否显示当前天气，默认 true
show_forecast: true   # 可选，是否显示预报，默认 true
forecast_rows: 5      # 可选，预报显示行数，默认 5
forecast_type: daily  # 可选，预报类型 'daily' (按天) 或 'hourly' (按小时)，默认 'daily'
secondary_info_attribute: forecast_hourly
```

## 📂 文件结构

- `dynamic-weather-card.js`: 核心逻辑代码。
- `dynamic-weather-style.js`: 样式文件。
- `dynamic-weather-const.js`: 常量定义、天气映射配置。
- `dynamic-weather-editor.js`: 可视化编辑器代码。
- `dynamic-weather-icons.js`: 图标映射文件。
- `weatherIcons.js`: 内置 SVG 天气图标数据。

## 📝 注意事项

- 推荐使用彩云天气等支持丰富天气状态的集成，以获得最佳视觉体验。

## 📌 关于本项目

本项目的灵感来自我在使用 Home Assistant 过程中的真实需求，希望能够让智能家居的信息展示更加美观、直观与实用。
项目的全部代码和功能均由人工智能辅助生成，并主要面向我的个人使用场景进行适配与优化。

我并非专业开发者，因此无法保证项目在所有环境下都能稳定运行，也无法确保对每个问题都能提供及时支持。
欢迎大家提出 issue 或建议，但请理解我可能无法解决所有问题。

