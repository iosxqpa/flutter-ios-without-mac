# gsy_github_app_flutter

GitHub 客户端。

| | |
|---|---|
| 上游 | [CarGuo/gsy_github_app_flutter](https://github.com/CarGuo/gsy_github_app_flutter) |
| 提交 | `f5e6565` |
| Flutter | 3.47.2 |
| Bundle ID | `com.shuyu.GSYGithubAppBundle` |

```bash
./build.sh gsy_github_app_flutter --install
```

工程里已经引用了插件包。

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `lib/common/net/address.dart:2:8: Error: Error when reading 'lib/common/config/ignoreConfig.dart': No such file or directory` | 这个文件放作者自己申请的 GitHub 登录参数，不进仓库，README 里写了要自己建 | 照 README 建一个，参数填占位的 |

## 改了什么

- `files/`：`lib/common/config/ignoreConfig.dart`：放 GitHub 登录参数（`CLIENT_ID`、`CLIENT_SECRET`）的文件，上游不带，README 里写了要自己建。这里放的是占位的值，能编过、能打开登录页，但登录不了；要登录就换成自己在 GitHub 申请的 OAuth App 的参数。

## 脚本做的步骤（doctor 和编译之外）

- `pod install`（`rive_native` 只支持 CocoaPods）。
