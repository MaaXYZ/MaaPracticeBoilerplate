# 如何开发

在开始开发前请先阅读 MaaFramework 开发文档的 [快速开始](https://maafw.com/docs/1.1-QuickStarted) 章节，以便你对 MaaFramework 有一个基本的了解。

~~同时，我们还提供了一个 [🎞️ 视频教程](https://www.bilibili.com/video/BV1yr421E7MW) 以供参考。~~ 视频中使用的版本较老，一切问题须以最新版文档为准。

## 开发前提

使用本教程进行开发则默认你遵守 MaaFramework 衍生项目的相关开发规范以及共识，所有的讨论也将基于以下前提。

0. 拥有一个 GitHub 账号并且已经登录  
1. 使用基于 git 作为版本控制工具  
  如果你还不会用，可以先在 [菜鸟教程](https://www.runoob.com/git/git-tutorial.html) 进行学习。  
2. 使用 GitHub 托管代码并使用相关 [CI/CD 工作流](https://docs.github.com/zh/actions)。
  项目中附带了一些基于 [GitHub Actions](https://docs.github.com/zh/actions) 的 CI/CD 工作流配置，你可以通过他们来自动进行测试以及将项目打包和发布。  
3. 了解本框架中一些常见的术语  
  MaaFramework 手册中的 [术语解释](https://maafw.com/docs/1.2-ExplanationOfTerms) 章节介绍了一些基本的专有术语。  

## 开发步骤

0. 使用 [本项目主页](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 右上角 `Use this template` - `Create a new repository` 来基于本模板创建您自己的项目。  
    _（如果你找不到这个按钮，说明你没有登录 GitHub 账号）_

1. 克隆你的项目（地址请修改为您基于本模板创建的新项目地址）。

    ```bash
    git clone https://github.com/<你的用户名>/<你的项目名称>.git
    ```

2. 下载 OCR（文字识别）资源文件 [ppocr_v6.zip](https://download.maafw.xyz/MaaCommonAssets/OCR/ppocr_v6/ppocr_v6-small.zip) 解压到 `assets/resource/model/ocr/` 目录下，确保路径如下：

    ```tree
    assets/resource/model/ocr/
    ├── det.onnx
    ├── keys.txt
    └── rec.onnx
    ```

> [!WARNING]
> 请注意，您不需要将 OCR 资源文件上传到您的代码仓库中。`.gitignore` 已经忽略了 `assets/resource/model/ocr/` 目录，且 GitHub workflow 在发布版本时会自动配置这些资源文件。

    _如果希望使用其他版本的模型，可以参考 [这个说明](https://github.com/MaaXYZ/MaaCommonAssets/tree/main/OCR)。_

3. 进行开发工作。请参考 [MaaFramework 相关文档](https://maafw.com/docs/1.1-QuickStarted)，并按您的业务需求修改 `assets` 目录下的 `resource` 资源文件以及 `interface.json` 文件，然后使用 [开发工具](https://maafw.com/docs/1.1-QuickStarted#%E8%B0%83%E8%AF%95) 进行调试。

    通常来说，您**不需要**为您的项目单独开发一套 UI，本模板附带了自动配置 _通用 UI_ 的持续集成（CI），使用方法请参考后续步骤。

4. 完成开发后，上传您的代码并发布版本。

    ```bash
    # 配置 git 信息（仅第一次需要，后续不用再配置）
    git config user.name "您的 GitHub 昵称"
    git config user.email "您的 GitHub 邮箱"
    
    # 提交修改
    git add .
    git commit -m "XX 新功能"
    git push origin HEAD -u
    ```

    如果您准备通过 PR 与他人协作，建议参考 [PR 规范](./pull_request_guidelines.md) 补充变更摘要、验证记录和必要的日志或截图。

5. 发布您的版本

    推送 `v*` 标签后，[发布工作流](/.github/workflows/install.yml) 会打包 Windows、macOS、Linux 的 [MXU](https://github.com/MistEO/MXU) 桌面版和 [MaaFwApp](https://github.com/Aliothmoon/MaaFwApp) Android APK。正式版（如 `v1.0.0`）和 RC（如 `v1.0.0-rc.1`）只使用正式版 MaaFramework 和 MXU。其他构建允许预发布依赖。可在工作流顶部指定依赖版本。

    Android 发版前请检查以下配置：

    - 在 [打包配方](/Android/pi-profile.yaml) 修改包名后缀和应用名称，并在 `assets/interface.json` 填写自己的 GitHub 仓库地址。默认打包 PI 资源和 OCR 模型，需要自定义 Agent 时请参考 [MaaFwApp 接入说明](https://github.com/Aliothmoon/MaaFwApp/blob/v0.2.2/INTEGRATION.md)。
    - 默认仅构建 arm64。需要 x86_64 或通用包时，取消工作流中 `android` 矩阵对应行的注释。
    - 在仓库的 `Settings → Secrets and variables → Actions` 添加 `KEYSTORE_BASE64`（签名文件的 Base64）、`KEYSTORE_PASSWORD`（密钥库密码）、`KEY_ALIAS`（密钥别名）和 `KEY_PASSWORD`（密钥密码）。请备份并持续使用同一密钥。非标签构建或未配置 `KEYSTORE_BASE64` 时使用临时签名，仅供测试，下次安装需卸载旧包，会丢失应用数据。
    - 分发时请保留各组件的许可证，并查看 [MaaFwApp 的 AGPL-3.0 许可证](https://github.com/Aliothmoon/MaaFwApp/blob/v0.2.2/LICENSE)。

    > [!NOTE]
    > 第一次操作前，需要**先**修改 GitHub 仓库设置 `Settings` - `Actions` - `General` - `Read and write permissions` - `Save`

    ```bash
    # 给最近的 commit 打上 v1.0.0 标签并推送
    git tag v1.0.0
    git push origin v1.0.0
    ```

    执行上述命令后，CI 会自动进行打包和发布，你可以在项目仓库的 `Actions` 页面中看到工作流的执行情况。如果一切顺利，运行结束后你可以在项目仓库的 `Releases` 页面中看到新发布的版本。更多有关 GitHub Actions 的内容请参考 [GitHub Actions 文档](https://docs.github.com/zh/actions)。

    _如果想要使用别的 [通用 UI](https://github.com/MaaXYZ/MaaFramework/#%E9%80%9A%E7%94%A8-ui)，请自行修改工作流的 [配置文件](/.github/workflows/install.yml)。_

## 常见问题

请参考 [FAQ](./faq.md)。

## 更多操作

请参考 [个性化配置](./custom_configure.md)（可选）。
