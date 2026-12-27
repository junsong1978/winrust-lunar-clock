# WinRust · Oxid dock 时钟小改（农历 + 两栏排版）

给 [WinRust](https://github.com/HuhDept/WinRust) 的 Oxid（macOS 风格）底部 dock 时钟做的一次排版改动，对应 **WinRust v0.8.7** 源码。

## 效果

```
10:35 • 周日    2026/12/27
                农历冬月十九
```

- 左栏：`时间 • 星期`，**17px 中粗，竖直居中**——上下范围与右栏两行的总高一齐，上下留白对称；
- 右栏：上行日期、下行农历，两行**分散对齐**到同一列宽（逐字均分字距，首字、末字左右两端咬齐）；
- 分隔圆点 `•`：**10px、字重 600**（加粗但不抢眼，仅起间隔作用），两侧各 5px 留白；
- 所有字号按 dock 高度等比：`h*0.333`(17px) / `h*0.196`(10px) / `h*0.255`(13px) / `h*0.235`(12px)，即 51px 栏高下的取值，DPI 缩放时同步。

![实际效果（10px 常规圆点实拍）](screenshots/live-10px-regular.png)

![10px 加粗圆点预览（同参数 GDI 离线渲染）](screenshots/preview-10px-bold.png)

> 第一张是实机截屏（圆点 10px、常规字重那一版）；第二张是最终版（圆点 10px、字重 600）按同一组 GDI 调用离线渲染的预览。补丁内为最终版。

## 补丁

`0001-oxid-dock-clock.patch`，基于官方 v0.8.7 源码包（`winrust-src-v0.8.7.zip`），已验证在干净源码上 `git apply` 无冲突，共 5 个文件：

| 文件 | 改动 |
|---|---|
| `plugins/topbar/src/mac.rs` | 时钟绘制：`clock_parts()` 四段（时间 / 星期 / 日期 / 农历）、`clock_fonts()` 四套字体、`justified()` 逐字均分字距实现分散对齐、`big_w()` 宽度、`clock_pad()/clock_gap()/clock_dot_air()` |
| `plugins/topbar/src/geometry.rs` | `clock_w()` 按新两栏计算时钟宽度 |
| `plugins/topbar/src/main.rs` | 新增 `mod lunar;` |
| `plugins/topbar/src/lunar.rs` | 农历换算（1901–2100），取自上游 main 分支同路径文件（同仓库、同许可） |
| `plugins/topbar/build.rs` | 仅影响非 MSVC 工具链：跳过 `/DELAYLOAD` 链接参数（MSVC 官方构建可忽略此文件） |

## 应用与构建

```bash
# 1. 下载官方 v0.8.7 源码并解压，进入源码根目录
git apply /path/to/0001-oxid-dock-clock.patch
cargo build --release -p topbar        # 官方路径：MSVC 工具链
# 2. 备份后用 target/release/topbar.exe 替换 C:\Program Files\topbar\topbar.exe，重启 topbar
```

说明：

- 用 GNU 工具链（`x86_64-pc-windows-gnu`）构建时还需要 `rc.exe`/`windres` 及 `query.dll` 的导入库（`libquery.a`），补丁里 `build.rs` 的改动就是为此；正常 MSVC 构建无需理会。
- 上游 `main` 分支的 topbar 已大幅重构（`mac.rs` 拆成 `mac/` 模块等），本补丁只对应 **v0.8.7** 源码，不适用于 main。
- 圆点字重：实测微软雅黑 UI 在 10–17px 下字重 600 的 `•` 墨迹最实（400 约 3×3px，600 约 4×3px，700/900 的 `•` 反而更小），故取 600。

## 许可

WinRust 为 Apache-2.0 / MIT 双许可，本补丁沿用；`lunar.rs` 为上游 main 分支原文件。
