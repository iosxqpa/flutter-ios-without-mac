# saber

手写笔记。

| | |
|---|---|
| 上游 | [saber-notes/saber](https://github.com/saber-notes/saber) |
| 提交 | `0c22757` |
| Flutter | 3.50.0 |
| Bundle ID | `com.adilhanney.saber` |

```bash
./build.sh saber --install
```

要先装：rustup。

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `toolchain '1.97.1-x86_64-unknown-linux-gnu' is not installed` | 依赖里的 Rust 代码指定了 Rust 版本，本机没装 | `rustup toolchain install 1.97.1 --profile minimal -t aarch64-apple-ios` |
| `module 'sentry_flutter' not found` | Flutter 3.50.0 发现没装 Xcode 就不把插件放进插件包；`sentry_flutter` 10.6 又只支持这一种装法，结果哪边都没装上 | `kxbuildfix flutter spm-enable` 改 Flutter 工具的一处判断，重新 doctor，再 `spm-link`、`pod install` |

第二个问题的原因在 kxbuild 这边：它会改 Flutter 工具让 Windows、Linux 上也能用插件包，但 3.50.0 上这一处没改成功，doctor 也不提示。

编译时依赖里别的 Rust 代码还会用到其他版本的 Rust（如 1.100.0），那些是构建工具自己用 rustup 装的，第一次编会多等一会儿。

## 脚本做的步骤（doctor 和编译之外）

- `prepare.sh`：`rustup toolchain install 1.97.1 --profile minimal -t aarch64-apple-ios`。
- Flutter 3.50.x：`kxbuildfix flutter spm-enable`。
- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`。
