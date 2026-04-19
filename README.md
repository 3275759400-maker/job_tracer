# 求职申请管理看板

Next.js 15 + TypeScript + Tailwind + `@dnd-kit` 看板：阶段列、拖拽、截止日、任务清单与本地持久化（`localStorage`）。

## 本地运行

```bash
npm install
npm run dev
```

浏览器打开 `http://localhost:3000`。

## 一个链接对外演示（推荐 Vercel）

1. 将本仓库推送到 GitHub / GitLab。
2. 打开 [vercel.com](https://vercel.com)，Import 该仓库，Framework Preset 选 **Next.js**。
3. 直接 Deploy，完成后得到 `https://xxx.vercel.app` 即提交用链接。

数据仍保存在访问者各自浏览器本地；若需账号与云端同步，可在现有结构上接后端与数据库。

## 脚本

| 命令            | 说明        |
|-----------------|-------------|
| `npm run dev`   | 开发        |
| `npm run build` | 生产构建    |
| `npm run start` | 启动生产服务 |
| `npm run lint`  | ESLint      |
