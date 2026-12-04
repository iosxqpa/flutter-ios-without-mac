# flutter_deer

商家端界面。

| | |
|---|---|
| 上游 | [simplezhli/flutter_deer](https://github.com/simplezhli/flutter_deer) |
| 提交 | `7b86fd0` |
| Flutter | 3.47.2 |
| Bundle ID | `com.weilu.flutterDeer` |

```bash
./build.sh flutter_deer --install
```

一次编过。

## 脚本做的步骤（doctor 和编译之外）

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程，不做的话报 `module 'xxx' not found`，见[插件没有接进 iOS 工程](https://iosxqpa.github.io/blog/flutter-apps-without-mac/#插件没有接进-ios-工程)。
- `pod install`。
