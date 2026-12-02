# Best-Flutter-UI-Templates

一组界面模板。

| | |
|---|---|
| 上游 | [mitesh77/Best-Flutter-UI-Templates](https://github.com/mitesh77/Best-Flutter-UI-Templates) 的 `best_flutter_ui_templates` |
| 提交 | `c85450c` |
| Flutter | 3.47.2 |
| Bundle ID | `com.example.bestFlutterUiTemplates` |

```bash
./build.sh Best-Flutter-UI-Templates --install
```

没有带原生代码的插件，不用 `spm-link`。

## 遇到过的报错

| 报错 | 原因 | 怎么改 |
|---|---|---|
| `font_awesome_flutter-10.12.0/lib/src/icon_data.dart:6:30: Error: The class 'IconData' can't be extended outside of its library because it's a final class.` | 项目一年没更新，依赖的旧版图标库的写法在新 Flutter 里不允许了 | `font_awesome_flutter` 升到 11.0 |
| `lib/hotel_booking/hotel_home_screen.dart:403:38: Error: The argument type 'FaIconData' can't be assigned to the parameter type 'IconData?'.` | 升级后图标的类型变了 | 三处 `Icon(FontAwesomeIcons.xxx)` 换成 `FaIcon(...)` |

这两个报错和有没有 Mac 无关，Mac 上用同样的 Flutter 也会报。日志最后一行是 `PhaseScriptExecution failed`，真正的原因在前面，要搜 `Error:`。

## 改了什么

- `project.patch`：`font_awesome_flutter` 从 `^10.12.0` 升到 `^11.0.0`；三处 `Icon(FontAwesomeIcons.xxx)` 换成 `FaIcon(...)`。
