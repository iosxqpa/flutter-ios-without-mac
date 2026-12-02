# samples-material_3_demo

Material 3 演示。

| | |
|---|---|
| 上游 | [flutter/samples](https://github.com/flutter/samples) 的 `material_3_demo` |
| 提交 | `a5bccd2` |
| Flutter | 3.50.0 |
| Bundle ID | `com.example.material3Demo` |

```bash
./build.sh samples-material_3_demo --install
```

这个仓库要求 Dart 3.14，所以用 Flutter 3.50.0。一次编过。

## 脚本做的步骤（doctor 和编译之外）

- Flutter 3.50.x：`kxbuildfix flutter spm-enable`。
- `kxbuildfix flutter spm-link`：把 Flutter 生成的插件包接进 iOS 工程。Mac 上 `flutter build ios` 会自动做，Windows、Linux 上没有这一步，不做的话报 `module 'xxx' not found`。
