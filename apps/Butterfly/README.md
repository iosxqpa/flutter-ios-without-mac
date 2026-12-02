# Butterfly

白板画板。

| | |
|---|---|
| 上游 | [LinwoodDev/Butterfly](https://github.com/LinwoodDev/Butterfly) 的 `app` |
| 提交 | `5eec2b5` |
| Flutter | 3.50.1 |
| Bundle ID | `dev.linwood.butterfly` |

```bash
./build.sh Butterfly --install
```

要先装：rustup。

项目指定 Flutter 3.50.1 这一个版本。带 Rust 代码。

3.50.1 和 3.50.0 一样，kxbuild 改 Flutter 工具时有一处没改上，`kxbuild doctor -v` 显示的却是 `already patched xcode_project.dart`，所以要 `kxbuildfix flutter spm-enable`。

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `Target build_hooks failed: Error: Building native assets failed.`，往上翻是 `RustBuilder: Ensuring 1.100.1 is installed` | 依赖里的 Rust 代码指定了 Rust 版本，本机没装 | `rustup toolchain install 1.100.1 --profile minimal -t aarch64-apple-ios` |

## 脚本做的步骤（doctor 和编译之外）

- `prepare.sh`：`rustup toolchain install 1.100.1 --profile minimal -t aarch64-apple-ios`。
- Flutter 3.50.x：先用它运行一次 `kxbuild doctor`，再 `kxbuildfix flutter spm-enable`。
- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`。
