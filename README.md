RIME and TRIME config
---
此repo用于存放个人使用的Rime和Trime(同文输入法)配置文件

日常使用小鹤双拼作为输入方案，同时辅以自定义同文输入法中的自定义主题

### 使用方法
将此repo的所有文件复制到Rime程序文件夹, 不同平台位置不同, 在此不在赘述
复制完成后，需要重新部署。

~~Android 上的同文输入法在选择部署之后会崩溃，这可能是因为词库过大的关系无法在手机上正常编译的关系(大约32Mb)。--> 崩溃的原因其实是因为symbols.txt中有重复，opencc无法处理重复的键~~

~~我个人的解决方案是在PC上编译完成后，将build文件夹的词库相关bin文件直接复制到手机的build文件夹中。~~

已在Windows 7 和 Linux 系统中测试相关输入法方案，均成功。

### 功能特性
- 小鹤双拼输入方案（[placeless_flypy.schema.yaml](placeless_flypy.schema.yaml)）
- 支持简体/繁体切换、Emoji、特殊符号及英文混输
- 支持**火星文**输入：在方案选单（`F4` 或 ``Ctrl+` ``）中切换 `地 / 煋` 开关即可开启或关闭火星文输出

### GitHub Actions 预编译词库下载
仓库配置了 GitHub Actions 工作流（`.github/workflows/build.yml`），在推送到 `master` 分支、创建 PR 或手动触发时会自动使用 `rime_deployer` 编译所有词库与方案，并将编译好的 `.bin` 文件打包为压缩包上传至 Actions Artifacts（在对应工作流运行页面的 **Artifacts** 区域可直接下载 `rime-bin` 压缩包；推送 `v*` 标签时也会同步发布到 GitHub Releases）。

下载解压后可将 `.bin` 文件直接放入 Rime / Trime 的 `build/` 目录中使用。

### 参考资料及感谢
- https://github.com/rime -- rime是最好用的输入法引擎，没有之一
- https://github.com/osfans/trime -- 同文输入法，开启安卓上使用rime的可能性
- https://github.com/fkxxyz/rime-cloverpinyin -- 大部分词库从此处得来
- https://placeless.net/blog/rime-squirrel-customization-2021 -- 参考部分双拼配置
- https://github.com/cxcn/danjing -- 单静主题, 用于安卓上的同文输入法
- https://github.com/iDvel/rime-ice -- 2023 添加，主要参考emoji以及英文共存部分
- https://github.com/tumuyan/rime-melt -- 2023 添加, 参考英文共存部分
- https://github.com/gaboolic/rime-frost -- 参考火星文 OpenCC 配置与词表
