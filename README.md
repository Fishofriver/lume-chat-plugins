# Lume Chat 插件管理仓库

这里是 Lume Android 的公开插件管理仓库：集中维护插件索引、签名公钥与发布入口，
每个插件由下方 git submodule 对应的独立子仓库维护源码清单与 Release 安装包。

## 默认插件源

应用 v1.0.1 起内置默认插件源：

```
https://github.com/Fishofriver/lume-chat-plugins/releases/latest/download/index.json
```

在应用「插件」页留空索引地址并点击「保存并加载索引」即可使用默认源，也可以填写自定义
索引地址覆盖默认值。

## 目录结构

- `index.json` — 经 Ed25519 签名的插件索引（同时作为 Release `v1.0.0` 附件发布）
- `public-key.txt` — 验证索引与安装包用的 32 字节 Ed25519 公钥（Base64）
- `plugins/runtime` — 子仓库 `lume-plugin-runtime`（虚拟运行环境 `lume.runtime.linux`）
- `plugins/office` — 子仓库 `lume-plugin-office`（办公文件能力 `lume.office.libreoffice`）

## 发布关系

- 虚拟运行环境 `v1.0.1` 安装包发布在 `lume-plugin-runtime` 的 Release `v1.0.1`。
- 办公文件插件 `v1.0.0` 安装包发布在 `lume-plugin-office` 的 Release `v1.0.0`。
- 本管理仓库的 Release `v1.0.0` 发布 `index.json`；索引内的 `downloadUrl` 指向上述
  子仓库 Release 附件。
- 子仓库只保存插件清单、说明和许可证文件，二进制 zip 不存入 Git（单个 29–235 MB）。

## 校验与签名

索引外层为 `{"payload": "<base64(JSON)>", "signature": "<base64(Ed25519 签名)>"}`；
签名对 `payload` 解码后的原始字节计算。应用安装前还会校验 zip 的 SHA-256 与
Ed25519 签名、ABI、应用版本、大小和依赖。私钥只保存在维护者本机，不提交到任何仓库。

公钥：`Kq5liwoM/Z050Tyt7hVmzWpXkO/oQ5k2ynjThV+Bp/4=`

## 更新插件

1. 在对应子仓库构建并发布新版本安装包到该子仓库的 GitHub Release；
2. 更新本仓库子模块并生成为新版本签名的 `index.json`（下载地址指向子仓库 Release）；
3. 在本管理仓库创建新的 Release，并上传新的 `index.json` 作为附件。默认源使用
   `releases/latest/download/index.json`，因此应用无需升级即可看到新索引。
