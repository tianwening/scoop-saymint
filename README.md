# Scoop bucket

这个目录保存 SayMint 的 Scoop bucket 源文件。它对应公开仓库 `tianwening/scoop-saymint`，用户安装方式：

```powershell
scoop bucket add tianwening/saymint
scoop install saymint
```

Scoop 会把 SayMint 装进自己的目录（`scoop\apps\saymint\current`），并创建 `saymint` 命令和开始菜单快捷方式。Windows 安装包未签名，首次运行可能提示未知发布者，选择「仍要运行」即可。

## 更新步骤

1. 在 SayMint 仓库执行 `python3 Scripts/update-scoop-manifest.py`，脚本读取公开仓库 `tianwening/saymint-releases` 的最新正式版本，生成 `bucket/saymint.json`。
2. 把 `bucket/saymint.json` 复制到 bucket 仓库的同名路径并提交。

生成内容包含版本号、下载直链、SHA-256、静默安装参数和卸载命令，全部来自真实 Release，不要手改。正式发布后由 `Scripts/publish-release.py` 自动同步到 bucket 仓库，无需手动复制。

详细背景见 [Scoop 分发方案](../docs/scoop-plan.md)。
