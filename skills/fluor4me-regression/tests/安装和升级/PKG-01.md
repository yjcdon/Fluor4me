# PKG-01 候选应用签名、身份和资源

**前置条件**　准备与当前源码版本一致的候选应用包。发布验收使用从待发布 ZIP 解出的应用。

**操作**　用 [package.test.py](package.test.py) 中的 `test_PKG_01` 检查候选应用包。

**预期结果**　签名有效，应用身份与源码一致，arm64 最低系统版本和所需资源符合构建声明。

在仓库根目录执行。构建流程有改动时，可分别检查 Debug 和 Release。

```sh
python3 skills/fluor4me-regression/tests/安装和升级/package.test.py '/path/to/Fluor4me.app'
```

需要构建时，使用 macOS Command Line Tools 和仓库已有的[构建命令](../../../../scripts/build-app.py)。先设置下载用的 HTTPS 代理。以下命令将产物放进独立目录，结束后将该目录移入系统废纸篓。

```sh
fluor_test_dir="$(mktemp -d)"
./scripts/build-app.py --sign - --output "$fluor_test_dir/Fluor4me.app"
python3 skills/fluor4me-regression/tests/安装和升级/package.test.py "$fluor_test_dir/Fluor4me.app"
```
