# fl_chart

图表。

| | |
|---|---|
| 上游 | [imaNNeo/fl_chart](https://github.com/imaNNeo/fl_chart) 的 `example` |
| 提交 | `77cbd37` |
| Flutter | 3.47.2 |
| Bundle ID | `dev.flchart.app` |

```bash
./build.sh fl_chart --install
```

一次编过。

## 脚本做的步骤（doctor 和编译之外）

- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
