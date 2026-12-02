# Rain

天气。

| | |
|---|---|
| 上游 | [darkmoonight/Rain](https://github.com/darkmoonight/Rain) |
| 提交 | `9afa1fd` |
| Flutter | 3.50.0 |
| Bundle ID | `com.example.rain` |

```bash
./build.sh Rain --install
```

项目要求 Flutter 3.50.0。一次编过。第一次打开会弹一次通知权限。

## 脚本做的步骤（doctor 和编译之外）

- Flutter 3.50.x：`kxbuildfix flutter spm-enable`。
- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`。
