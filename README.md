# 雨夜街角·24H 便利店 (Rainy Konbini) - 3D 沉浸式交互线上便利店

这是一个可以“走进去”的三维交互式 Web 应用（课程设计作品）。入口是日式雨夜街角微缩景观，可拖拽旋转观察；点击自动门进入店内后，可在货架间第一人称漫游、射线拾取商品、加入购物袋，再到收银台结算支付、查看订单与小票。

> 📦 **源码说明**：请下载仓库根目录下的 `rainy-konbini-source.zip` 压缩包，解压后即可在本地运行查看。
> 📄 **设计报告**：项目内附有详细的课程设计报告（`.docx` 格式），记录了架构设计与实现细节。

## 🛠 技术栈
| 层次 | 技术 |
| :--- | :--- |
| **框架** | Vue 3.5 (Composition API + `<script setup>`) |
| **路由** | Vue Router 5.5 (hash 路由、登录守卫、redirect 回跳、404) |
| **状态管理** | Pinia 4.1 (8 个 Store: auth / catalog / cart / orders / ui / dayNight / season / audio) |
| **三维渲染** | Three.js 0.187 (场景、材质、Raycaster、Pointer Lock、EffectComposer + UnrealBloomPass) |
| **语言与构建** | TypeScript 5.9、Vite 8.4 (Rolldown，手动分包 three/vendor) |
| **音频/测试** | Web Audio API 程序化背景音乐 + 雨声 / Playwright-core 端到端测试 |
| **样式** | 手写 CSS 设计系统 (深蓝雨夜主题)，无 UI 组件库 |

## ✨ 核心亮点 (工程化与性能)
- **三维与业务解耦**：`StreetScene` / `StoreScene` 只负责渲染、相机、射线和动画，通过回调把事件交给 Vue，再由 Pinia + 模拟 API 处理，三维层不碰 LocalStorage 和路由。
- **模拟后端**：使用 `api.ts` (Promise + 延迟) 模拟 AJAX，把校验、计价、库存扣减、订单生成收敛到一层；将来换真实后端只需保持函数签名。
- **二次计价防篡改**：结算页价格只作预览，提交时重新读取商品、库存、优惠码计算最终金额，保证显示与成交一致。
- **性能优化**：首屏预编译着色器、Bloom 半分辨率、雨滴隔帧更新、阴影按需更新、`three/vendor` 手动分包。
- **丰富交互**：第一人称 WASD 行走 + AABB 碰撞，准星射线拾取；支持四季与昼夜切换；全程纯前端数据存储在 `localStorage`。

## 🚀 本地运行指南
**要求**：Node.js 20+，浏览器需支持 WebGL 2.0 (Chrome / Edge)。

```bash
# 1. 解压后进入项目目录
cd rainy-konbini

# 2. 安装依赖 (国内网络建议指定镜像)
npm install --registry=https://registry.npmmirror.com

# 3. 启动开发服务器
npm run dev

演示账号: demo / demo1234 (登录页可一键填入)
```
