# ICPCWorkbench-plugins

[ICPC 备赛工作台（icpc-workbench）](https://github.com/ZF3373/icpc-workbench) 的**官方插件仓库**。

工作台的「插件」设置页从这里读取官方插件索引，用户点击安装后下载插件包、校验签名并安装。

- 索引地址（由 GitHub Pages 提供）：<https://zf3373.github.io/ICPCWorkbench-plugins/index.json>
- 插件包存放位置：本仓库的 [Releases](https://github.com/ZF3373/ICPCWorkbench-plugins/releases)
- 插件开发说明与示例：见主仓库的 `docs/superpowers/specs/2026-12-10-external-plugin-design.md` 与 `docs/examples/plugins/`

## 索引格式

`index.json` 是一个静态 JSON 文件，结构如下：

```json
{
  "version": 1,
  "plugins": [
    {
      "id": "example-oj",
      "name": "示例 OJ",
      "version": "1.0.0",
      "kind": "platform",
      "description": "一句话说明",
      "author": "ZF3373",
      "apiVersion": 1,
      "downloadUrl": "https://github.com/ZF3373/ICPCWorkbench-plugins/releases/download/example-oj-v1.0.0/example-oj-1.0.0.zip",
      "sha256": "<插件包的 SHA-256>"
    }
  ]
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 插件 id，与包内 `plugin.json` 的 `id` 一致 |
| `name` | 是 | 显示名称 |
| `version` | 是 | 版本号 |
| `kind` | 是 | 插件类型：`platform` / `feature` / `review-scheduler` / `ai-provider` |
| `apiVersion` | 是 | 插件接口版本，当前为 `1` |
| `downloadUrl` | 是 | 插件 zip 包的下载地址 |
| `sha256` | 强烈建议 | zip 包的 SHA-256，下载后比对，不一致则拒绝安装 |
| `description` / `author` / `size` | 否 | 说明、作者、包大小（字节） |

## 发布一个插件

1. **打包**：插件目录内必须有 `plugin.json`（清单）与入口文件；清单需通过主程序的校验。
2. **签名**：官方插件必须带有主程序信任的公钥签发的签名，否则安装时会被拒绝。在主仓库的 `server` 目录下运行：

   ```bash
   npx tsx scripts/sign-plugin.ts <插件目录> --key <私钥.pem>
   ```

   脚本会在插件目录里生成 `signature.json`。私钥只放在发布机上，不要提交到仓库。
3. **压缩**：把整个插件目录压成 zip（根目录直接是 `plugin.json`，或外面套一层同名文件夹均可）。
4. **上传**：在本仓库新建一个 Release，把 zip 作为附件上传。
5. **更新索引**：计算 zip 的 SHA-256（Windows：`certutil -hash 文件.zip SHA256`；macOS / Linux：`shasum -a 256 文件.zip`），在 `index.json` 的 `plugins` 里新增或更新对应条目，然后提交。

## 说明

- 索引通过 GitHub Pages 发布，需要在本仓库的 **Settings → Pages** 中开启（Deploy from a branch → `main` / 根目录）。
- 工作台对索引有 24 小时本地缓存；索引更新后，用户在插件页点「刷新」即可立即看到。
- 工作台内置的官方公钥登记在主仓库的 `server/src/plugins/trustedKeys.ts`。
