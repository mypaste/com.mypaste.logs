# 日志

MyPaste extension `com.mypaste.logs` (version `1.0.1`).

本次运行的操作日志：查看、筛选、清空并切换 Info / Debug 记录级别。只有安装并启用这个扩展时宿主才记录；扩展停用后缓冲随即清空。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `a1a2cfd2975f61a90e0decd0c1467e375e0f7694`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `panel.html`: the settings menu page, drawing the host's rows and calling the four closed `logs.*` methods.

## 致谢

本扩展没有引入第三方代码，实现由本项目自己完成；日志条目与筛选只读宿主提供的日志。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
