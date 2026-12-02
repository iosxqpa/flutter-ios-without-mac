# flutter-tetris

俄罗斯方块。

| | |
|---|---|
| 上游 | [boyan01/flutter-tetris](https://github.com/boyan01/flutter-tetris) |
| 提交 | `25354c4` |
| Flutter | 3.47.2 |
| Bundle ID | `com.example.flutterTetris` |

```bash
./build.sh flutter-tetris --install
```

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `module 'audioplayers_darwin' not found` | 工程没引用插件包 | 把插件包加进工程 |
| `unable to resolve module dependency: 'Flutter'` | 插件包里的代码要用 Flutter 框架，编译它时框架还没准备好 | 在工程的 scheme 里加一个编译前的动作，先准备 Flutter 框架 |

这两处改动就是 `kxbuildfix flutter spm-link` 做的事。

## 脚本做的步骤（doctor 和编译之外）

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
