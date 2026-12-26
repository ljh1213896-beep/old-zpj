# 李建华个人作品集（旧版）

`old-zpj`（npm 包名 `lijianhua-portfolio`）是李建华早期制作的个人作品集网站，定位为「空间设计师 / AI 设计师 / 环境设计师」的线上展示页。现已由主站 [`ljh-0408.pages.dev`](https://github.com/ljh1213896-beep/ljh-0408.pages.dev) 接替，本仓库作为旧版归档保留。

## 这个站点是做什么的

- 以「作品集第三页目录」为骨架重组浏览路径：访客可以从目录快速进入各类作品，也可以按时间线与分类浏览完整图集。
- 集中展示 7 组项目：循析而栖（毕业设计 / 运城盐湖生态修复）、万千炁象（品牌视觉系统）、地球之盐（盐湖湿地与盐文化场景）、Medieval Pirate（中世纪元素中古店）、秋风市集（城市更新创意集市）、汐月书庭（图书馆改造）、数字游民社区办公空间。
- 另含个人介绍、获奖与学术经历、个人优势与联系方式；背景带星空粒子动效。

## 页面板块

单页锚点式结构，板块都定义在 `src/main.jsx`：

| 锚点 | 内容 |
| --- | --- |
| `#hero` | 首屏姓名与「萬千炁象」主题 |
| `#directory` | 作品目录索引 |
| `#about` | 个人简介与设计定位 |
| `#credentials` | 获奖与学术经历 |
| `#projects` | 精选项目卡片 |
| `#cases` | 作品集内页，以长图（`public/assets/` 下的 webp）逐页展示方案 |
| `#strengths` | 个人优势 |
| `#contact` | 联系方式 |

## 技术栈

Vite 6 + React 19 + TypeScript 5.7 + `@vitejs/plugin-react` 4 + lucide-react，纯静态单页应用，无后端与数据库；所有文案和项目列表都写在 `src/main.jsx` 中，图片素材位于 `public/assets/`。

## 本地运行

```bash
pnpm install
pnpm dev       # http://127.0.0.1:5173
pnpm build     # 输出到 dist/
pnpm preview   # 本地预览构建结果
```

## 部署

`pnpm build` 生成纯静态的 `dist/`，可直接部署到 Cloudflare Pages 等静态托管平台；仓库内未配置 GitHub Actions 自动部署。
