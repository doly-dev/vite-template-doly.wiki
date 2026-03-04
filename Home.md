Welcome to the vite-template-doly wiki!

## 常见问题

### 配置 mock 和 proxy

> 参考：[vite-plugin-mock-dev-server](https://github.com/pengzhanbo/vite-plugin-mock-dev-server)、[server.proxy](https://cn.vitejs.dev/config/server-options.html#server-proxy)

### 兼容低版本浏览器

> 参考：[@vitejs/plugin-legacy](https://github.com/vitejs/vite/tree/main/packages/plugin-legacy)

**下面是兼容 `ie11` 示例：**

安装依赖

```shell
pnpm add @vitejs/plugin-legacy terser -D
```

`vite.config.ts` 配置

```diff
+ import legacy from '@vitejs/plugin-legacy';

export default defineConfig({
  plugins: [
    // ...,
+    legacy({
+      targets: ['ie >= 11'],
+      additionalLegacyPolyfills: ['regenerator-runtime/runtime'],
+    }),
  ],

  // ...,
  build: {
    // ...,
+    minify: 'terser',
+    terserOptions: {
+      compress: {
+        warnings: false,
+        drop_console: true,
+        drop_debugger: true,
+        pure_funcs: ['console.log']
+      }
+    }
  },
-  esbuild: {
-    drop: isProd ? ['console', 'debugger'] : []
-  }
});
```

### 使用 keep-alive

> 参考：[集成 keep-alive](https://doly-dev.github.io/cra-template-doly-site/latest/index.html#/docs/example-keep-alive)

### 环境变量和模式

> 参考：[环境变量和模式](https://cn.vitejs.dev/guide/env-and-mode.html)

常见的使用场景是 本地开发（mock）、本地联调（proxy）。

一般在不同环境设置不同的请求 `url` 。

<mark>本地开发</mark>时，需要使用 mock 接口数据，将请求 `url` 设置为空，请求本地服务。

```yaml
# .env.development
VITE_APP_API=''
```

<mark>本地联调</mark>时，需要通过 proxy 代理请求真实接口，避免跨域等问题。

```yaml
# .env
VITE_APP_API='https://api.example.com'
```

除此之外，还可以用 `.env.*.local` 本地变量存放用户信息等，便于本地开发调试。

### 删除测试相关依赖和配置


1. 删除 `vitest.steup.ts` `src/pages/home/__snapshots__` `src/pages/home/Home.test.tsx` 文件

2. `vite.config.ts` 删除配置

```diff
- /// <reference types="vitest" />

-  // https://cn.vitest.dev/guide/
-  test: {
-    globals: true,
-    environment: 'jsdom',
-    setupFiles: ['./vitest.setup.ts']
-  }
```

3. `package.json` 删除依赖和脚本

```diff
"scripts": {
-  "test": "export NODE_OPTIONS=--experimental-require-module && vitest"
},

"devDependencies": {
-  "@testing-library/jest-dom": "^6.9.1",
-  "@testing-library/react": "^16.3.2",
-  "@testing-library/user-event": "^14.6.1",
-  "jsdom": "^27.4.0",
-  "vitest": "^4.0.18",
}
```

### 关闭页面切换动画

`src/router.tsx`

```diff
const router = createHashRouter(
  createRoutesFromElements(
    <Route
      path="*"
      element={(
        <AnimatedRoutes
          routes={routes}
+         animated={false}
        />
      )}
    />
  )
);
```

### 非组件模块中如何跳转页面

> 参考：[React Router](https://reactrouter.com/)

正常页面中的跳转

```typescript
import { useNavigate } from 'react-router-dom'

function Component(){
  const navigate = useNavigate();
  return (
    <div>
      <a onClick={()=>{navigate('/path')}}></a>
    </div>
  )
}
```

非组件模块

如 `utils/utils.ts`

```typescript
import router from '@/router';

function toLoginPage() {
  router.navigate('/login');
}
```

### 路由如何配置重定向

例如首页重定向到列表页， `src/router.tsx`

```typescript
{
  index: true,
  element: <Navigate to="/repos/list" replace />,
  title: '首页'
}
```

### 开发时修改 src/router.tsx 文件，控制台出现警告信息

```shell
[vite] hmr invalidate /src/main.tsx Could not Fast Refresh ("true" export is incompatible). Learn more at https://github.com/vitejs/vite-plugin-react-swc#consistent-components-exports
```

这是因为 `src/router.tsx` 导出的不是一个组件，且只在修改该文件时产生该警告信息。暂时没有发现什么影响，可以先无视它。

### 使用 PWA

> 参考：[vite-plugin-pwa](https://vite-pwa-org.netlify.app/)

安装依赖

```shell
pnpm add vite-plugin-pwa -D
```

`vite.config.ts` 配置

```diff
+ import { VitePWA } from 'vite-plugin-pwa';


export default defineConfig({
  plugins: [
    // ...,
+  VitePWA({
+    registerType: 'autoUpdate',
+    devOptions: {
+      enabled: true
+    },
+    workbox: {
+      globPatterns: ['**/*.{js,css,html,ico,png,svg,jpg,jpeg,gif}']
+    },
+    manifest: {
+      name: 'vite-template-doly',
+      description: 'a vite template',
+      short_name: 'VTD',
+      display: 'standalone',
+      background_color: '#ffffff',
+      theme_color: '#ffffff',
+      icons: [
+        {
+          src: '/logo.png',
+          sizes: '100x100', // touch图标，建议提供192x192、512x512
+          type: 'image/png'
+        }
+      ]
+    }
+  })
  ],
  // ...
})
```

本地开发可以在浏览器开发者工具 `应用-Service workers` 查看。

_注意： 如果要取消已注册的 Service Worker ，请查阅 [Unregister Service Worker](https://vite-pwa-org.netlify.app/guide/unregister-service-worker.html#unregister-service-worker)。如果只是本地开发或预览取消注册 Service Worker ，可以在`浏览器开发工具-应用-Service Worker` 点击 “取消注册” 即可。_

### 使用 Tailwind CSS

> 参考：[Install Tailwind CSS with Vite](https://tailwindcss.com/docs/guides/vite)、[Using with Preprocessors](https://tailwindcss.com/docs/using-with-preprocessors)

如果使用 Tailwind CSS 的话，不建议再使用 `less` ，可以先卸载 `pnpm rm less` ，然后将 `*.less` 文件名改为 `*.css` 。

> 卸载 `less` 后，如果还要使用嵌套规则和 `import` ，需要安装对应的 `postcss` 插件。

安装 Tailwind CSS

```shell
pnpm add tailwindcss -D

npx tailwindcss init -p
```

`postcss.config.js` 配置

```diff
export default {
  plugins: {
    // ...
+   tailwindcss: {}
  }
};
```

`tailwind.config.js` 配置

```diff
/** @type {import('tailwindcss').Config} */
export default {
+ content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  //...
}
```

`src/index.css` 添加 Tailwind 指令

```diff
+ @tailwind base;
+ @tailwind components;
+ @tailwind utilities;
// ...
```

### 本地运行构建结果

将 `vite.config.ts` 的 `base` 改为 `'/'`，然后执行以下命令：

```shell
pnpm build        # 构建
npx vite preview  # 本地启用服务访问 dist
```

### 本地构建包含mock数据，用于演示

> [plugin-config#build](https://vite-plugin-mock-dev-server.netlify.app/guide/plugin-config#build)、[构建独立部署的mock服务](https://vite-plugin-mock-dev-server.netlify.app/guide/mock-service)

`.env.production.local` 设置 API 地址

```diff
+ VITE_APP_API='http://localhost:8080'
```

`vite.config.ts` 配置构建 mock 服务

```diff
- plugins: [react(), useMock && mockDevServerPlugin()],
+ plugins: [react(), useMock && mockDevServerPlugin({ build: true })],
```

运行构建

```shell
pnpm build
```

进入 `dist/mockServer` 目录安装依赖，启用服务

```shell
cd dist/mockServer
pnpm install
pnpm start
```

然后再打开另一个终端，回到项目根目录，运行预览

```shell
cd ../..
npx vite preview
```

浏览器访问 <http://localhost:4173/> 即可。

### 分析构建产物

```shell
pnpm analyze
```

运行上面命令，会自动设置`sourcemap=true`进行构建，构建完成后自动打开产物分析页面。

> 默认使用的是 [source-map-explorer](https://www.npmjs.com/package/source-map-explorer)，你可以自行使用其他工具，例如 [rollup-plugin-visualizer](https://www.npmjs.com/package/rollup-plugin-visualizer)

### 构建分包配置

> 参考：[rollup output.manualChunks](https://cn.rollupjs.org/configuration-options/#output-manualchunks)

`vite.config.ts`

```diff
build: {
  outDir: BUILD_PATH,
  sourcemap: !!GENERATE_SOURCEMAP,
+  rollupOptions: {
+    output: {
+      // experimentalMinChunkSize: 20 * 1024,
+      manualChunks(id) {
+        if (
+          id.includes('/node_modules/react/') ||
+          id.includes('/node_modules/react-dom/') ||
+          id.includes('/node_modules/scheduler/')
+        ) {
+          return 'react';
+        }
+        if (id.includes('/node_modules/')) {
+          return 'vendor';
+        }
+      }
+    }
+  }
},
```

### 设置 React Compiler

> 参考：[react-compiler 安装](https://zh-hans.react.dev/learn/react-compiler/installation#vite)

如果 React 版本不是 `19` ，需要指定 [target](https://zh-hans.react.dev/reference/react-compiler/target)，并安装依赖 `pnpm add react-compiler-runtime@latest -D`




