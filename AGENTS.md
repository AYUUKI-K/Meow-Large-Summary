# 喵喵大总结 · 开发指引（给 AI 和维护者）

SillyTavern（ST）扩展：把较早的聊天楼层整理成一份总结，存进一本全局世界书，再隐藏已总结的原文，让长聊天省上下文又不失忆。用户说明见 `README.md` / `USAGE.md`，界面原则见 `DESIGN.md`，给其他脚本的接口见 `INTEGRATION.md`，宿主兼容记录见 `COMPATIBILITY.md`。`CLAUDE.md` 只有一行 `@AGENTS.md`，这份是权威版本。

## 目录

| 位置 | 内容 |
|---|---|
| `manifest.json` | ST 扩展清单：入口、版本号、`generate_interceptor` |
| `index.js` | 主流程：存档、总结、保存、切档、注入、发送前检查、界面绑定（大文件，按函数名 `grep -n` 定位，别通读） |
| `modules/` | 拆出去的独立部分：`world-book.js` 读写世界书，`host-api.js` 宿主版本适配，`injection-proof.js` 注入核实，`gemini-shield.js` 抗外审/抗截断，`summary-*.js` 提示词与流式，`settings*.js` 设置与界面模板，`floating-panel.js` 悬浮窗 |
| `style.css` / `assets/` | 样式 / 图片 |
| `tests/` | 回归测试（Node 内置 test runner，无依赖）；`ui-smoke.mjs` 是本地模拟酒馆页面，不是测试文件 |
| `scripts/` | `fetch-compat-hosts.mjs` 下载固定版本的宿主源码到 `output/hosts/`（已忽略），供宿主契约测试 |
| `package.json` | 只放开发命令，没有依赖 |

## 环境与命令

- Node.js 22（已验证）。不需要 `npm install`。
- `npm test`：语法检查 + 全部回归（429 项）。宿主契约测试没有 `output/hosts/` 时会标为 skipped。
- `npm run hosts`：拉取 ST 1.14–1.18、TauriTavern 2.3.0 / Canary 的固定源码，之后 `npm test` 就不再跳过。
- `npm run smoke`：打开 `http://127.0.0.1:8786` 的模拟酒馆（`?host=1.14`、`?host=tauri` 切换宿主），用 Playwright 点界面、截图。它不是真实酒馆，不能证明真机行为。

## 必须守住的设计

1. **热路径不碰网络**：切聊天、每次发送前只读内存。`context.updateWorldInfoList()` 会让 ST 重新下载整包设置（含所有预设，可达几十 MB），只能在「列表里找不到这本书」时调用（见 `hasWorldBook()`）。
2. **世界书条目一律存为关闭**。`lightCurrentMemory()` 监听 `WORLDINFO_ENTRIES_LOADED`，只在宿主本次扫描的临时数组里打开当前聊天的条目；切档不写世界书。别改回「切档时翻开关、写文件」。
3. **生成拦截器是同步的**（`meowLargeSummaryGenerationInterceptor`）：只做内存判断，要么放行要么 `abort`，不 `await`。
4. **发送前保护**（`memoryBlockReason()`）：书被取消全局启用就重新勾上；整本书被删且当前聊天有总结时拦下普通发送（`quiet` 放行），等用户在首页选择：从聊天存档恢复（`memoryBackup`）/ 恢复隐藏原文 / 继续。
5. **原文核对先于调用模型**：总结前核对来源指纹，失配就停，不悄悄改写旧总结或楼层显隐。
6. **兼容范围**：ST 1.14–1.18 和 TauriTavern。用到宿主新接口时走 `modules/host-api.js`，并在 `tests/host-contracts.mjs` 加对应的源码契约。
7. 不在设置、日志、世界书里存密钥或连接地址；外部线路的连接信息只在内存里。

## 改动流程

1. 先 `git status`。不干净说明有人手改过，先单独提交一笔再动手。
2. 小步改，优先复用已有函数，不为一处用途新建抽象。行为变化必须配回归测试（`tests/regression.mjs` 的 `fixture()`；只看最终注入什么就用 `litUids(f)`）。
3. `npm test` 全过；动了界面就用 `npm run smoke` 在 390px 和桌面宽度各看一次。
4. 版本号写在 `manifest.json` 和 `index.js` 的 `EXTENSION_VERSION` 两处：修 bug 动第三位，新功能或行为变化动第二位。`CHANGELOG.md` 顶部加一节，写给用户看的话。
5. 提交说明一句话说清改了什么，正文写为什么。用户从 GitHub `main` 更新（酒馆扩展管理或蓝图的「检测与安装更新」），所以**推送就等于发布**：推送前要有明确授权。
6. 换行由 `.gitattributes` 统一（`* text=auto`）；Windows 上的克隆用 `core.autocrlf=true`、`core.filemode=false`，否则会出现整仓的假修改或权限位变化。
