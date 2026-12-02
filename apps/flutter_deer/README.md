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

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`。
