# kojike

即刻（Jike）个人页圈子统计工具：统计个人页动态在哪些圈子发过、各发了多少条。**App 版可按浏览对象统计任意用户；Web 版只统计当前登录用户自己。**

- **App 版**（[app/](app/)）—— LSPosed 模块，注入即刻 App，被动拦截个人页分页请求累计数据
- **Web 版**（[web/](web/)）—— 油猴脚本（单一事实来源）+ Chrome 扩展（由 `web/extension/build.mjs` 从脚本生成），作用于 [web.okjike.com](https://web.okjike.com)

## 使用（网页版）

网页版有两个发行版，功能一致，任选其一，都作用于 [web.okjike.com](https://web.okjike.com)。网页版只统计当前登录用户自己；App 版可按浏览对象统计任意用户。

### 油猴脚本

1. 在浏览器安装 [Tampermonkey](https://www.tampermonkey.net/) 扩展
2. Tampermonkey 管理面板 → 新建脚本 → 用 [`web/jike-circle-stats.user.js`](web/jike-circle-stats.user.js) 的全文替换模板并保存（或直接把该文件拖进浏览器）
3. 打开（或刷新）[web.okjike.com](https://web.okjike.com)，登录后进入自己的个人主页

### Chrome 扩展

1. 下载 Release 里的 `jike-circle-stats-extension-v*.zip` 并解压（或直接用仓库的 `web/extension/` 目录）
2. Chrome 打开 `chrome://extensions` → 右上角开启「开发者模式」→「加载已解压的扩展程序」→ 选择解压后的目录
3. 打开 [web.okjike.com](https://web.okjike.com)，扩展会自动生效

### 怎么用

- 进入自己的个人主页后**上下滚动动态流**，脚本会被动累计已经加载的动态（数据存 localStorage，跨会话累计）
- 点左侧导航栏底部（头像上方）的柱状图入口打开统计面板（悬停 tooltip 显示「圈子统计 · N 条」）
- 面板一级是圈子列表（按条数降序）→ 点圈子看动态明细 → 点动态卡片跳转宿主动态详情
- 面板顶部「📈 图表」看饼图 / 柱状图 / 折线图及按年统计；「全量」自动翻页抓取自己的全部动态；「清空」清掉当前登录用户的统计
- 在其他人的主页或非个人主页点入口，会提示网页版只支持统计当前登录用户

更详细的说明见 [web/README.md](web/README.md)。

## 构建

```bash
# App 版（输出 app/build/outputs/apk/debug/app-debug.apk）
./gradlew assembleDebug

# Web 版扩展 zip
cd web/extension && node build.mjs
```

## 发布

推送 `v*` 标签触发 GitHub Actions（[.github/workflows/release.yml](.github/workflows/release.yml)）自动构建 APK 与扩展 zip 并发布到 Release：

```bash
git tag v1.0.1 && git push origin v1.0.1
```

版本号从 tag 注入构建（`moduleVersion` / `moduleVersionCode`），无需手改 gradle。

## 许可证

双重许可（[LICENSE](LICENSE)）：使用者任选 **MIT** 或 **GPL-3.0** 之一遵守即可。

## 目录

| 目录 | 说明 |
|---|---|
| `app/` | LSPosed 模块（Kotlin，Xposed API） |
| `web/` | 油猴脚本 + Chrome 扩展，[web/README.md](web/README.md) |
