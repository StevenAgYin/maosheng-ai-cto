# 茂盛大叔 AI CTO / Mac 司徒

Mac 司徒是「茂盛大叔AI高管团」的本机执行工作台，用来把 AI CTO 的技术任务连接到你 Mac 上的 Codex / Claude Code。

你可以先在小程序里和 AI CTO 对话，让它帮你拆技术方案、生成执行指令；安装 Mac 司徒并保持在线后，AI CTO 可以把明确授权的技术任务派发到你的本机工作目录。

## 入口

- 服务号：茂盛大叔学社
- 小程序：茂盛大叔AI高管团
- 本机工具：Mac 司徒

扫码进入小程序：

![茂盛大叔AI高管团小程序码](assets/miniapp-qrcode.jpg)

## 下载 Mac 司徒

最新版下载页：

<https://github.com/StevenAgYin/maosheng-ai-cto/releases/latest>

扫码打开下载页：

![Mac 司徒下载二维码](assets/download-qrcode.png)

## 选择哪个安装包

- Apple Silicon Mac（M1/M2/M3/M4）：下载 `arm64.dmg`
- Intel Mac：下载 `x64.dmg`
- 如果 `.dmg` 下载异常，可以改用同架构的 `.zip`

## 安装步骤

1. 下载对应架构的 `.dmg`。
2. 打开 `.dmg`，把「茂盛大叔AI高管团 Mac司徒」拖入 Applications。
3. 首次打开如果被 macOS 拦截，右键点击应用，选择「打开」。
4. 登录卧龙凤雏账号。
5. 在设置里确认 AI CTO 通道为 Codex，并填写你的项目目录。
6. 保持 Mac 司徒在线，再回到小程序或 H5 里的 AI CTO 对话。

## AI CTO、Mac 司徒和 Codex 的关系

- AI CTO：在「茂盛大叔AI高管团」里和你对话，负责理解需求、拆方案、生成工程任务。
- Mac 司徒：安装在你 Mac 上的工作台，负责接收 AI CTO 派发的本机任务。
- Codex / Claude Code：真正进入你的项目目录，执行代码检查、修改、构建、测试等动作。

AI CTO 不会自动操作你的电脑。只有当 Mac 司徒在线，并且你在对话中明确提出执行类任务时，才会进入本机执行流程。

## 当前版本

- 版本：v0.1.0
- 状态：内测版，暂未做 Apple Developer ID 签名和 notarization
- 支持：macOS，Apple Silicon / Intel

## 常见问题

### 为什么显示 Mac 离线？

请确认 Mac 司徒已经打开、已登录，并且网络正常。Mac 司徒需要保持运行，AI CTO 才能看到在线状态。

### Codex 命令怎么填？

默认可使用：

```bash
codex exec --skip-git-repo-check
```

项目目录请填写你的本机项目绝对路径，例如：

```bash
/Users/yourname/WORK/your-project
```

### 能不能直接公开我的本机代码？

不会。Mac 司徒只在你的电脑本机运行，任务执行范围由你配置的项目目录和本机权限决定。不要把密钥、`.env` 或敏感文件提交给任何外部系统。

## 反馈

请通过服务号「茂盛大叔学社」或小程序「茂盛大叔AI高管团」联系顾问。
