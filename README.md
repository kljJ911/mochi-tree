# 奶家冬日树 · MochiFamily 3D Soft-Body Tree

一座可以自由旋转、互动的冬夜 3D 软体树：64 只奶家成员、17 款带 PBR 材质的角色模型、6 套配色、5 种空间阵型，以及麦吹、手势、围炉、拍立得留影等玩法。

## 打开方式

- **在线浏览**：<https://kljj911.github.io/mochi-tree/>
- **桌面版**：双击桌面上的 `MochiTree.lnk`。本地服务仅监听 `127.0.0.1:8787`，不向局域网开放。
- **重新构建或自托管**：把本目录整个上传到任意静态网站托管即可。页面不使用服务端接口、数据库或账号系统。

建议使用桌面版 Microsoft Edge 或 Chrome，并开启硬件加速。首次进入树阵时可稍等几秒，让本机缓存 17 个 3D 角色模型。

## 可以玩什么

- 拖动旋转视角，滚轮缩放；在树上点击、拖动奶娃。
- 左上角 **换角色** 可选择 17 位成员或全族混排；**召唤 +3**、**弹跳波**、**散落** 会改变舞台状态。
- 底部切换 **圣树 / 心阵 / 镜湖 / 星图 / 星轨**，也可以切换表情、镜头和 **围炉**。
- 右上角可开 **麦吹**、**手势**、树梢信笺、**拍立得留影**、手机扫码牌和外观设置。
- 摄像头手势与麦克风功能由浏览器按需请求权限；不授权不影响 3D 浏览、换角色和其他玩法。手势运行时需要允许摄像头，建议在 HTTPS 或 `localhost` 下使用。

## 本目录是什么

本目录是依据用户提供的 `mochi-tree-src.zip` 中**根目录的较新版本**（`src/`、`styles/`、`index.html`）生成的静态生产构建。原压缩包里的 `mochi-tree/` 子目录是较早的多文件版本，未用作本次页面入口。

原压缩包没有附带构建产物和公共模型文件。部署时做了以下可复现的补全：

1. 使用 esbuild 0.25.12 将 ES 模块构建为 `dist/main.js`、`dist/mochi-3d-renderer.js`、`dist/chunk.js`，并将样式合并压缩为 `dist/app.min.css`；首屏预加载指向实际生成的 `dist/mochi-3d-renderer.js`。
2. 从包内较早版本的同一项目目录补回 `assets/audio/naiwa-voices.mp3` 和 `vendor/three/`。
3. 从 `CREDITS.md` 所署名的公开项目 [sheepbooy/naiwa-models](https://github.com/sheepbooy/naiwa-models) `v1.0.0` 取得 17 个 32k 面轻量预览 `.glb`，按角色对应关系改名为页面引用的文件名；模型字节未作修改。具体对应见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
4. 将 `@mediapipe/hands@0.4.1675469240` 的完整运行时与模型放到 `vendor/mediapipe/`，使手势功能可不依赖外网 CDN；原代码在本地不可用时仍保留外部兜底。
5. 在样式入口补了一个页面引用但源令牌中缺失的 `--mf-font-sans` 字体回退。应用源码 `src/` 未改动。

## 本地运行与开发

页面使用原生 ES Modules，应通过 HTTP 访问，而不是直接双击 `index.html`。最简单的本地服务：

```powershell
python -m http.server 8787
```

然后打开 `http://127.0.0.1:8787/`。桌面安装包内的 `runtime/server.mjs` 是另一个零依赖的 Node 静态服务器，默认只绑定回环地址。

构建命令（可选）：

```powershell
esbuild src/main.js --bundle --format=esm --splitting --outdir=dist --entry-names=[name] --chunk-names=[name] --minify --target=es2020
esbuild styles/app-entry.css --bundle --minify --outfile=dist/app.min.css
```

## 素材、署名与使用范围

- **3D 角色模型**：`sheepbooy/naiwa-models`，© 2026 sheepbooy，采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)；仅限非商业使用，须保留署名。许可证全文见 `THIRD_PARTY/naiwa-models-LICENSE.txt`。
- **Three.js r180**：MIT，见 `THIRD_PARTY/three-LICENSE.txt`。
- **MediaPipe Hands**：Apache-2.0，见 `THIRD_PARTY/mediapipe-LICENSE.txt`。
- 项目原有署名与使用说明保留在 `CREDITS.md`。公开发布或再分发前，请同时遵守这些第三方条款；如需商业使用，应另行取得模型权利人的许可或替换模型素材。
