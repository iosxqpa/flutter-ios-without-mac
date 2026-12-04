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

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程，不做的话报 `module 'xxx' not found`，见[插件没有接进 iOS 工程](https://iosxqpa.github.io/blog/flutter-apps-without-mac/#插件没有接进-ios-工程)。
- `pod install`（`sqflite` 只支持 CocoaPods）。
