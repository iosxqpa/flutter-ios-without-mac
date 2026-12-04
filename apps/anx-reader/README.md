# anx-reader

电子书阅读器。

| | |
|---|---|
| 上游 | [Anxcye/anx-reader](https://github.com/Anxcye/anx-reader) |
| 提交 | `0c7fc1a` |
| Flutter | 3.47.2 |
| Bundle ID | `com.anxcye.anxReader` |

```bash
./build.sh anx-reader --install
```

带一个分享扩展，27 个带原生代码的插件。

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `The file ".../ios/shareExtension/shareExtension.entitlements" could not be opened: ... no such file or directory` | 工程里写的目录是小写的 `shareExtension`，仓库里的目录是大写的 `ShareExtension`。Mac 的文件系统默认不区分大小写，所以作者那边没问题；Linux 区分 | `ln -s ShareExtension ios/shareExtension` |
| `Provisioning profile "dev" doesn't include the App Groups capability. target=shareExtension` | 扩展的能力文件找得到了，里面也有 App Group | 链接建好之后再去掉一次能力 |
| `lib/models/sync_state_model.dart:4:6: Error: Error when reading 'lib/models/sync_state_model.freezed.dart': No such file or directory`（同类的很多条） | 生成的代码不在仓库里，要自己生成 | `dart run build_runner build --delete-conflicting-outputs`（上游 README 里写了这一步） |

第一个问题是 Linux 才有的；第三个在 Mac 上也要做。

## 脚本做的步骤（doctor 和编译之外）

- `prepare.sh`：`ln -s ShareExtension ios/shareExtension`。
- `prepare.sh`：`dart run build_runner build --delete-conflicting-outputs` 生成代码，约 50 秒。
- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
- `pod install`。
- `kxbuildfix appcaps rm-cap --all`（要在建好链接之后，不然找不到扩展的能力文件）。

## 去掉的能力

去掉了主 App 和分享扩展的 App Group。它是分享扩展把文件交给主 App 用的，去掉后从别的 App「分享到」这个阅读器多半不能用，没有实测。
