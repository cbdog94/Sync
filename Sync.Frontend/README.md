# 前端

基于 Vue 3 + TypeScript + Vite + Element Plus

## 技术栈

- **Vue 3** - Composition API
- **TypeScript** - 类型安全
- **Vite** - 现代构建工具
- **Element Plus** - UI 组件库
- **VueUse** - 组合式 API 工具集
- **pnpm** - 高效包管理器

## 环境要求

- Node.js ^22.22.0 或 >=24.11.0
- pnpm 10.27.0（与 package.json 中的 packageManager 保持一致）

## 安装 pnpm

```bash
npm install -g pnpm
```

## 开始

```bash
# 进入前端目录
cd Sync.Frontend

# 安装依赖
pnpm install
```

## 开发

```bash
# 启动开发服务器 (http://localhost:3000)
pnpm dev
```

开发时会自动代理 `/syncbackend` 请求到 `http://localhost:5000`，需同时启动后端。

## 构建

```bash
# 构建生产版本（输出到 ../Sync.Backend/wwwroot）
pnpm build

# 预览构建结果
pnpm preview

# 类型检查
pnpm type-check
```

## 更新依赖

使用 TypeScript 7 原生编译器（`tsc`），同时通过 `typescript` 别名保留
`@typescript/typescript6` 兼容 API，供 `vue-tsc` 使用。`pnpm type-check`
和 `pnpm build` 仍使用 `vue-tsc` 检查 Vue 单文件组件。

```bash
# 更新当前版本范围内的依赖（保留 TypeScript 兼容别名，避免预发布版本）
pnpm update

# 验证锁文件、编译器和构建
pnpm install --frozen-lockfile
pnpm exec tsc --version
pnpm exec tsc --noEmit
pnpm type-check
pnpm build
```

## 项目结构

```
src/
├── api/              # API 服务层
│   └── index.ts
├── views/            # 页面组件
│   ├── SyncView.vue
│   ├── ExtractView.vue
│   ├── UploadView.vue
│   └── DownloadView.vue
├── App.vue           # 根组件
├── main.ts           # 应用入口
└── vite-env.d.ts     # 类型声明
```
