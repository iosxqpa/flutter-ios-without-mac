# E-commerce-Complete-Flutter-UI

电商界面。

| | |
|---|---|
| 上游 | [abuanwar072/E-commerce-Complete-Flutter-UI](https://github.com/abuanwar072/E-commerce-Complete-Flutter-UI) |
| 提交 | `6d35616` |
| Flutter | 3.47.2 |
| Bundle ID | `com.example.shop` |

```bash
./build.sh E-commerce-Complete-Flutter-UI --install
```

一次编过。

## 脚本做的步骤（doctor 和编译之外）

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`（`sqflite` 只支持 CocoaPods）。
