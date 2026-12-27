# 木鱼琐语

木鱼精灵的个人博客，由 Gridea 迁移至 Hexo。

## 分支说明

- `main`：站点构建产物（`hexo generate` 输出），GitHub Pages 从此分支提供服务
- `source`：Hexo 站点源码（主题、配置、Markdown 源文件）
- `archive/gridea`：迁移前 Gridea 旧站点的存档（2026-09-19 最后更新）

## 本地开发

```bash
npm install
npm run build     # 生成 public/
npm run serve     # 本地预览 http://localhost:4000
```

## 发布流程

```bash
npm run build
git add -A && git commit -m "deploy"
# 将 public/ 内容强制推送到 main 分支
```

文章新增或修改后：改 `source/_posts/` → `npm run build` → 推送 main。

> AI生成
