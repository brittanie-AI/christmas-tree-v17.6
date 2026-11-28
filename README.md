# christmas-tree-v17.6

纯 CSS + Canvas 手写的圣诞树页面，单文件、零外部依赖，可直接丢到 GitHub Pages。

## 结构

```
christmas-tree-v17.6/
├── index.html    # 全部内容：样式、DOM、脚本都在这一个文件里
├── .nojekyll     # 告诉 GitHub Pages 别走 Jekyll 处理
└── README.md
```

## 效果

- 三层 `clip-path` 三角形拼出的松树 + 树干，沿用 [Abiola 的 CSS 树](https://abiolafarounbiblog.hashnode.dev/creating-an-animated-christmas-tree-with-css) 结构
- 树顶星星 `pop` 缩放 + 光晕呼吸
- 12 颗彩球错峰闪烁（5 种颜色、独立延迟）
- Canvas 飘雪，密度随视口自适应，页面不可见时自动暂停
- 点击圣诞树会摇晃一下
- 右下角按钮用 WebAudio 实时合成《Jingle Bells》，不加载任何音频文件
- 响应式缩放（760px / 460px 两档），支持 `prefers-reduced-motion`

## 本地预览

直接双击 `index.html`，或在目录内起个静态服务：

```bash
python -m http.server 8000
```

## 部署到 GitHub Pages

1. 新建仓库（例如 `christmas-tree-v17.6`），公开（Public）
2. 把 `index.html`、`.nojekyll`、`README.md` 上传到 `main` 分支根目录
3. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，Save
4. 等 1 分钟左右访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 说明

树体造型参考 Abiola Esther Farounbi 的公开 CSS 教程思路，雪景、飘雪、铃声、交互与响应式为本次改写新增，代码全部重写为单文件实现。
