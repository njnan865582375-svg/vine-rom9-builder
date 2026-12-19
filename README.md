# vine-rom9-builder

在 GitHub Actions 云端构建 `VineOS` 可导入的 **Android 9 (API 28, arm64) `.vrom`** 镜像。

工作流：`.github/workflows/build-vineos-rom9.yml`

## 做什么

- 下载 Google 官方 AOSP Android 9 arm64 模拟器系统镜像（无 GApps、无 root）
- 从 GPT 磁盘镜像中提取 ext4 分区（`system.img` / `vendor.img`）
- 裁剪预装应用、字体、媒体与 TTS，写入 `ro.config.low_ram=true`
- `resize2fs -M` 压缩镜像，按 VineOS 文档打包为 `manifest.json + system.img + vendor.img + ramdisk.img + kernel` 的 `.vrom`
- 输出 SHA-256，超过 1.5 GB 时自动分卷
- 上传 artifact；勾选 `create_release=true` 时额外发布到 Releases

## 运行

仓库 → Actions → `Build VineOS Android 9 .vrom` → `Run workflow`

可调参数：

| 输入 | 默认 |
|---|---|
| `rom_id` | `vine-rom-9` |
| `rom_display_name` | `Android 9.0 Pie (AOSP slim, arm64)` |
| `base_image_url` | Google AOSP API 28 arm64 模拟器镜像 |
| `create_release` | `false` |
| `compress` | `false`（`zip -0`，与 VineOS 文档一致） |

## 取用产物

- 每次运行在 Actions 的 **Artifacts** 里（`vine-rom-9`，含分卷与 `SHA256SUMS.txt`）
- 或在 `create_release=true` 时从 **Releases** 下载分卷

合并分卷：

```bash
cat vine-rom-9.vrom.part.00 vine-rom-9.vrom.part.01 > vine-rom-9.vrom
sha256sum -c SHA256SUMS.txt
```

然后在 VineOS：`Home → ROMs → 导入` 选择 `.vrom`。

## 说明

`.vrom` 约 1.6 GB，**不会放在仓库文件里**（GitHub 单文件上限 100 MB），只通过 Actions artifact / Releases 分发。
