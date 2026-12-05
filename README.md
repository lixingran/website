# 个人主页 · Personal Website

一个简洁的个人作品集页面，纯 HTML + CSS 实现，无构建依赖，开箱即用。

## 功能

- 响应式布局，适配桌面与移动端
- 平滑滚动、无障碍焦点样式、`prefers-reduced-motion` 支持
- 模块化分区：首页 Hero、精选作品、关于我、联系方式
- 单文件实现，易于部署

## 使用

1. 克隆仓库

   ```bash
   git clone https://github.com/lixingran/website.git
   ```

2. 直接打开 `index.html`，或用任意静态服务器预览

   ```bash
   python3 -m http.server
   ```

3. 打开 http://localhost:8000 查看效果

## 自定义

页面内容目前为示例占位，建议替换：

- 标题与姓名：搜索 `你的名字` / `YOUR NAME`
- 项目示例：`#work` 区块中的三个示例项目
- 联系邮箱：`hello@example.com`
- 配色主题：`<style>` 顶部的 CSS 变量（`--bg`、`--ink`、`--accent` 等）

## 部署

可一键开启 GitHub Pages（Settings → Pages → Source 选择 `main` 分支根目录）。
