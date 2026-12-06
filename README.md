# Blender poliigon 插件汉化补丁 / Blender Poliigon plugin localization patch

> 非官方社区汉化补丁，与 Poliigon 官方无关联。
> Unofficial community Chinese-language patch; not affiliated with Poliigon.

适用于 **Poliigon Blender Addon v1.17.0**（Blender 2.83+，在 Blender 5.3 上验证通过）。

## 汉化效果示例

补丁覆盖主界面按钮、面板标签，以及官方 API 全部 **247 个分类**的三级下拉列表。部分对照：

| 位置 | 原版（English） | 汉化后 |
|---|---|---|
| 主分类 | All Assets / All Models / All Textures | 全部素材 / 全部模型 / 全部贴图 |
| 主分类 | All HDRIs / All Free | 全部 HDRI / 全部免费 |
| 面板按钮 | Browse Assets / Search Assets / Filter | 浏览素材 / 搜索素材 / 筛选 |
| 模型三级分类 | Bathroom / Furniture / Kitchen | 浴室 / 家具 / 厨房 |
| 贴图三级分类 | Brick / Wood / Nature | 砖墙 / 木材 / 自然 |
| HDRI 三级分类 | Coastal / Environment / Urban | 海岸 / 环境 / 城市 |

> 分类中文名取自 Poliigon 官方分类 API 的全量快照，非逐词机翻。

<img width="1080" height="849" alt="plug截图3" src="https://github.com/user-attachments/assets/5723ac6d-54da-4100-b52a-63855273309b" />
<img width="1080" height="849" alt="plug截图2" src="https://github.com/user-attachments/assets/56823df8-33ac-4003-b37f-091eeaf03366" />
<img width="1080" height="849" alt="plug截图1" src="https://github.com/user-attachments/assets/5ed71a83-0a5c-4aa0-9fb7-e4225c3911ef" />

---

## 这是补丁，不是插件本体

本仓库**不包含** Poliigon 插件本体，也不包含任何付费素材。你需要先从
[Poliigon 官网](https://www.poliigon.com/blender) 安装官方插件 v1.17.0，再运行本补丁。

补丁只修改插件的界面文字与分类显示，不涉及账号、登录、下载、素材或任何功能逻辑的改动。

## 包含内容

- 主界面、面板、对话框、通知、资产浏览器的英文标签汉化
- 官方分类 API 的 247 个分类名称 → 中文（三级下拉列表）
- 新增语言包 `zh-CN/LC_MESSAGES/addon-core.mo`
- 安装 / 卸载脚本（自动备份与还原）
- 自检脚本 `verify_zh.py`

## 安装（Windows）

1. 确认已安装官方 Poliigon 插件 **1.17.0**（版本不符会被脚本跳过）
2. 下载并解压本补丁包
3. 右键 `install.ps1` → **使用 PowerShell 运行**
   - 若提示执行策略限制，改用：
     ```
     powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
     ```
4. 脚本会自动：
   - 扫描所有 Blender 版本的插件目录
   - 校验插件版本与补丁文件完整性（SHA256）
   - 把原文件备份到你的用户下载目录（`%USERPROFILE%\Downloads\poliigon-zh-backup_<时间戳>`）
     - 若该目录不存在，则回退到补丁所在文件夹下的 `backup\`
   - 安装汉化并写入安装标记（备份的实际路径记录在标记里，卸载时自动读取）
5. 重启 Blender

> 脚本检测到已安装汉化时会跳过，避免覆盖。如需重装，请先卸载。
>
> 从 GitHub 仓库克隆时，语言包为文本形式 `addon-core.mo.b64`（GitHub 文件接口不支持二进制）；
> `install.ps1` 会自动将其解码为真正的 `.mo` 文件，无需手动处理。发布页下载的压缩包（.7z）已含二进制语言包。

## 卸载（还原原版）

右键 `uninstall.ps1` → **使用 PowerShell 运行**（或同样的 `-ExecutionPolicy Bypass` 命令）。
脚本会从备份还原原文件并移除安装标记，然后重启 Blender 即可。

## 自检

在 Blender 中切换任意区域为 **Python Console**，执行：

```python
exec(compile(open(r"你的解压路径\verify_zh.py", encoding="utf-8").read(), "verify", "exec"))
```

看到 `RESULT: PASS - 完整汉化已生效。` 即表示成功。若失败，先确认已完全退出并重启 Blender。

## 已知限制

- **版本绑定**：仅支持 v1.17.0。官方插件更新后补丁可能失效，需要重新适配；更新前建议先卸载本补丁
- **分类快照**：中文分类来自当前官方 API 的 247 个名称，官方日后新增分类会显示为英文
- 本补丁只改界面显示文字，不改变任何插件行为

## 许可

Poliigon 插件 `__init__.py` 头部声明 **GPL-2.0-or-later**，随插件分发的 `LICENSE.txt`
为 **GNU GPL v3**（完整文本见 [LICENSE](LICENSE)）。本补丁作为其修改/衍生作品，
按同样的 GPL 许可条款发布。补丁所附翻译文本由社区贡献，按同样许可提供。

`Poliigon` 是相应权利人的商标，本仓库仅描述兼容性，不主张任何商标权利。

## Disclaimer

This is an unofficial community translation patch. Use at your own risk.
Always back up your addon before patching. The authors are not responsible for any data loss.
