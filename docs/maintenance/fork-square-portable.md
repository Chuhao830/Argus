# 直角界面 · 便携版改造与维护说明

本仓库是 [Ray-lea/Argus](https://github.com/Ray-lea/Argus) 的第三方改造分支，只做两件事：

1. **界面全部改成直角**（窗口边框 + 所有控件圆角），其余功能、数据格式与上游保持一致。
2. **免安装便携包**：设置、历史、日志、临时文件都写在程序同级的 `data\` 里，不写系统盘。

改造目标是"随时能跟上上游"，所以所有改动都压在极少数几个函数上，业务代码一行没动。

---

## 1. 改动清单

改完只有 6 个文件，按作用分三层：

| 层 | 文件 | 改动 | 作用 |
| --- | --- | --- | --- |
| 绘制层 | `vendor/gpui-pre/src/geometry.rs` | `Corners<Pixels>::scale()` 开头判断 `square_corners()`，为真时返回零值；同文件新增 `SQUARE_CORNERS` 静态开关与 `set_square_corners()` / `square_corners()` | 所有圆角在进入场景前变 0，一处生效，全界面直角 |
| 窗口层 | `vendor/gpui-pre-windows/src/util.rs`、`window.rs` | 新增 `configure_square_corners()`（`DWMWCP_DONOTROUND`），在每个窗口创建后调用 | Windows 11 默认给窗口圆角，这里要求 DWM 不圆 |
| 应用层 | `src-gpui/src/shell.rs`、`shell/desk.rs`、`shell/flyout.rs` | `round_corners()` 改为 `square_corners()`，设 `DWMWCP_DONOTROUND` | 桌面监控窗与浮出窗原本显式设为圆角，改回直角 |
| 应用层 | `src-gpui/src/lib.rs` | `run()` 开头 `set_square_corners(true)` 与 `install_portable_environment()` | 打开直角开关；便携模式下改写 `TMP`/`TEMP` |
| 便携 | `src-gpui/src/native_runtime.rs` | 新增 `portable_root()`、`install_portable_environment()`；`Paths::directory()` 在便携模式下改走 `data\` | 数据目录重定向的唯一入口 |
| 打包 | `.github/workflows/portable.yml`、`packaging/portable/` | 便携包构建与包内说明文件 | 产出 Portable zip |

### 圆角为什么只改一处

上游所有可见圆角都是 `Style` 里的 `Corners<Pixels>`，绘制前统一经过 `scale(scale_factor)` 变成设备像素再进 `Scene`。把这一步的结果清零，等于整体取消圆角，而源码里几百处 `.rounded(px(6.))` 一个都不用改 —— 上游更新时这些文件照常合并，不会冲突。

刻意**没有**清掉的自绘圆形：托盘图标、状态点、加载环等用像素循环画的指示器（`shell/tray_icon.rs`、`shell/taskbar_draw.rs` 里手算半径的地方）。它们是指示圆点不是界面圆角，保留更自然；若也要直角，把对应 `radius` 改成 0 即可。

### 便携模式怎么判定

程序启动时看 `argus.exe` 所在文件夹：

- 存在 `portable.txt`，或存在 `data\` 目录 → 便携模式；
- 否则完全走上游逻辑（`%APPDATA%`、`%LOCALAPPDATA%`）。

便携模式下的路径映射：

| 上游 | 便携包内 |
| --- | --- |
| `%APPDATA%\dev.argus.taskmanager` | `data\config\` |
| `%LOCALAPPDATA%\dev.argus.taskmanager` | `data\local\` |
| 历史记录（默认） | `data\local\history\` |
| 日志 | `data\local\logs\` |
| `%TEMP%` | `data\temp\` |

测试标识（`dev.argus.taskmanager.test.*`）优先级高于便携模式，测试环境行为不变。

---

## 2. 构建便携包

不用本地编译环境，全部在 GitHub Actions 完成：

1. 推到 `square-corners` 分支会自动触发 **Actions → Portable**，也可以在 Actions 页面手动 `Run workflow`。
2. 跑完在对应 run 的 **Artifacts** 里下载 `Argus-portable-x64`，解压得到 `Argus_<版本>_x64_Portable.zip`。
3. 包内结构：

```
Argus_<版本>_x64_Portable\
  argus.exe
  portable.txt        便携标记（删掉即回普通模式）
  使用说明.txt
  data\               首次运行自动写入设置、历史、日志、临时文件
```

工作流做的事：`pnpm install` → `node scripts/build.mjs --arch x64`（等价上游 `start.bat build`）→ 组装目录 → `Compress-Archive` → 上传 artifact。需要 ARM64 时改 `--arch arm64`，并在步骤里换成 `stable-aarch64-pc-windows-msvc` 工具链（runner 用 `windows-11-arm`）。

---

## 3. 跟随上游更新（核心流程）

一次性配置：

```bash
git clone https://github.com/<你的账号>/Argus.git
cd Argus
git remote add upstream https://github.com/Ray-lea/Argus.git
```

每次上游发版后：

```bash
git fetch upstream --tags
git switch square-corners
git rebase upstream/main          # 或 git merge upstream/main
# 解决冲突（只可能出现在下面 4 处，见"冲突处理"）
git push --force-with-lease
```

`git push` 后 `portable.yml` 自动重建便携包，下载新 artifact 即可，无需重新研究代码。

### 冲突处理

按概率从高到低：

1. `vendor/gpui-pre/src/geometry.rs` 的 `Corners::scale` —— 上游若改了 `scale` 实现，把我们的 `if square_corners() { return Corners::default(); }` 重新加回函数开头即可（实质改动 3 行）。
2. `vendor/gpui-pre-windows/src/window.rs` 的 `configure_dwm_dark_mode(hwnd, appearance);` 之后一行 —— 重新加上 `configure_square_corners(hwnd);`。
3. `src-gpui/src/native_runtime.rs` 的 `Paths::directory` —— 保持"测试标识优先 → 便携模式 → 环境变量"的顺序，`portable_root()` 与 `install_portable_environment()` 整段可以原样搬。
4. `src-gpui/src/lib.rs` 的 `run()` 开头两行调用 —— 位置随意，只要在任何写盘之前。

上游若新增窗口，`configure_square_corners` 在平台层统一调用即可，不必逐个窗口改。

### 升级后自检（3 步）

1. 打开主窗口，看标题栏内外四角是否直角；
2. 进设置页、进程页右键菜单，看卡片与弹层是否直角（对应 `Corners::scale` 生效）；
3. 关掉程序，确认 `data\config\`、`data\local\history\` 有内容，且 `%APPDATA%\dev.argus.taskmanager` 未新建。

---

## 4. 已知限制

- 便携包不提供应用内更新（上游免安装版本就没有），更新方式是覆盖 `argus.exe`、保留 `data\`。
- "替换系统任务管理器"、"特权服务"、"开机自启"这些功能本身就要写系统位置和注册表，属于用户显式开启的行为，不属于"运行过程中偷偷写系统盘"；便携包不默认开启。
- 显卡驱动、DirectX 运行库仍会在系统盘缓存着色器，这部分由驱动决定，程序无法接管。
- 上游文档里的界面截图仍是圆角，与实际界面不一致属预期。
- 本分支为个人改造，未做代码签名；上游的签名与自动更新链路不适用于本包。

## 5. 许可

上游为 AGPL-3.0-or-later，本分支沿用同一许可，源码随仓库公开。二次分发请保留原作者署名与许可。
