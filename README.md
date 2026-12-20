<p align="center">
  <a href="https://open.urdeer.top/kuncode"><img src="resources/kuncode/capybara-pixel.png" alt="KunCode水豚图标" width="120" /></a>
</p>

<h1 align="center">KunCode</h1>

<p align="center">一款内置离线助手困困AI的中文代码编辑器，支持Windows和macOS。</p>

<p align="center">
  <a href="https://github.com/Deer603/KunCode/releases/tag/V2.0.0"><img src="https://img.shields.io/badge/release-V2.0.0-65a87d?style=flat-square" alt="正式发行V2.0.0" /></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-527565?style=flat-square" alt="MIT许可证" /></a>
  <a href="#下载安装"><img src="https://img.shields.io/badge/Windows-x64-527565?style=flat-square" alt="Windows x64" /></a>
  <a href="#下载安装"><img src="https://img.shields.io/badge/macOS-arm64%2Fx64-527565?style=flat-square" alt="macOS arm64与x64" /></a>
  <a href="https://github.com/Deer603/KunCode/releases"><img src="https://img.shields.io/github/downloads/Deer603/KunCode/total?style=flat-square&amp;color=65a87d" alt="发行附件累计下载量" /></a>
</p>

<p align="center">
  <a href="#困困ai怎么用"><img src="https://img.shields.io/badge/%E5%9B%B0%E5%9B%B0AI-1522%E6%9D%A1%E7%A6%BB%E7%BA%BF%E8%AF%AD%E6%96%99-65a87d?style=flat-square" alt="困困AI内置1522条离线语料" /></a>
  <a href="product.json"><img src="https://img.shields.io/badge/extension_API-1.133.0-527565?style=flat-square" alt="扩展API1.133.0" /></a>
  <a href="#从源码运行"><img src="https://img.shields.io/badge/Node.js-24.18.0-527565?style=flat-square" alt="源码开发使用Node.js24.18.0" /></a>
  <a href="https://github.com/Deer603/KunCode/stargazers"><img src="https://img.shields.io/github/stars/Deer603/KunCode?style=flat-square&amp;color=65a87d" alt="GitHub Stars" /></a>
  <a href="https://github.com/Deer603/KunCode/issues"><img src="https://img.shields.io/github/issues/Deer603/KunCode?style=flat-square&amp;color=527565" alt="GitHub Issues" /></a>
  <a href="https://github.com/Deer603/KunCode/commits"><img src="https://img.shields.io/github/last-commit/Deer603/KunCode?style=flat-square&amp;color=527565" alt="最近更新" /></a>
</p>

<p align="center">
  <a href="https://open.urdeer.top/kuncode">项目官网</a> ·
  <a href="#下载安装">下载安装</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#困困ai怎么用">困困AI</a> ·
  <a href="#从源码运行">源码运行</a> ·
  <a href="#构建windows安装包">Windows打包</a> ·
  <a href="#构建macos安装包">macOS打包</a>
</p>

603基于[Code - OSS](https://github.com/microsoft/vscode)定制了KunCode。打开一个项目文件夹，就能在同一个窗口里写代码、查找文件、运行终端命令、调试程序和查看Git改动。遇到问题时，可以直接在聊天面板里问困困AI。它从本地语料中匹配回复，离线也能用。

## 下载安装

[KunCode V2.0.0](https://github.com/Deer603/KunCode/releases/tag/V2.0.0)提供以下3个安装包。直接安装即可，无需为编辑器另装Node.js或编译工具。

| 操作系统 | 处理器 | 下载安装包 |
| --- | --- | --- |
| Windows10及以上 | x64 | [KunCode-Windows-x64-2.0.0.exe](https://github.com/Deer603/KunCode/releases/download/V2.0.0/KunCode-Windows-x64-2.0.0.exe) |
| macOS12及以上 | Apple Silicon（M系列） | [KunCode-macOS-arm64-2.0.0.pkg](https://github.com/Deer603/KunCode/releases/download/V2.0.0/KunCode-macOS-arm64-2.0.0.pkg) |
| macOS12及以上 | Intel | [KunCode-macOS-x64-2.0.0.pkg](https://github.com/Deer603/KunCode/releases/download/V2.0.0/KunCode-macOS-x64-2.0.0.pkg) |

Mac用户可在苹果菜单的“关于本机”查看芯片或处理器。两个PKG分别适配对应架构，均未使用Developer ID签名，也未经Apple公证。首次安装或启动遇到系统拦截时，请先确认安装包来自上面的发行页，再按系统提示查看“隐私与安全性”中的选项。

### 第一次打开项目

1. 在Windows上运行EXE并按向导安装。在Mac上打开PKG，按向导将KunCode安装到“应用程序”文件夹。
2. 启动KunCode，选择“文件”→“打开文件夹”，选中项目目录。左侧资源管理器会列出项目文件，单击文件即可编辑。
3. 选择“终端”→“新建终端”，按项目的说明运行命令。需要语言支持时，打开“扩展”视图，从[Open VSX](https://open-vsx.org/)安装相应工具，并按项目要求配置解释器、编译器或SDK。
4. 想先试试困困AI，可以在聊天面板的“提问”模式输入`@kunkun /about`，查看它能回答哪些问题。

KunCode没有后台更新服务。升级时请从[发行页](https://github.com/Deer603/KunCode/releases)下载对应平台的新安装包。想修改编辑器本身，请看[从源码运行](#从源码运行)。

## 主要功能

- 在编辑器中跨文件查找和替换，切换到集成终端执行项目命令，用调试器检查断点和变量。
- 在源代码管理视图中对比文件改动、暂存更改并提交到Git仓库。
- 通过扩展为Python、C/C++、Java和ESP-IDF等开发环境添加语言支持。
- 使用简体中文界面和像素水豚主题，保留自己设置的主题和聊天选项。
- 用困困AI梳理报错、学习计划和小组分工。回复逐字显示，支持中途取消，中文和表情都按完整字符输出。

KunCode的产品版本是2.0.0，扩展API兼容版本为1.133.0，与[对应的上游版本](https://github.com/microsoft/vscode/blob/4bef75520b2f8d1d76a1e44962dbada7a7b34a7b/package.json)一致。编辑器按API版本判断扩展兼容性，原先兼容的`^1.x`扩展可以继续使用。

## 困困AI怎么用

在聊天面板中选择`Kunkun AI`，也可以直接输入`@kunkun`并跟上问题。写清你正在做什么、遇到了什么现象、已经试过哪些方法，更容易找到合适的回复。

```text
@kunkun Python报ModuleNotFoundError，装了包还是找不到
@kunkun Git提交到了错误分支，怎么处理？
@kunkun 论文题目太大，选题范围收不住
@kunkun 小组任务全压给我，最后都要我收尾
@kunkun 困教练，今天任务太多，帮我排一下
```

| 命令 | 用途 |
| --- | --- |
| `@kunkun /about` | 查看语料数量和助手能力 |
| `@kunkun /random` | 随机抽取一条普通场景回复 |

困困AI按关键词从1522条原创场景语料中选择回复。简短追问会参考最近的问题，并尽量避开刚用过的回复。遇到信息不足的提问，它会请你补充细节。它不联网检索，不调用大模型，也不会修改项目文件。

| 语料主题 | 条数 | 内容 |
| --- | ---: | --- |
| 编程与开发 | 502 | 语言问题、Git、依赖、调试、测试、性能、工程协作与AI使用 |
| 校园与生活 | 520 | 课堂、复习、考试、论文、小组、社团、室友、沟通与求职 |
| 日常与协作 | 500 | 任务安排、信息判断、工具选择、消费、数字生活与正式沟通 |

其中43条困教练语料分布在编程和日常主题中，明确要求教练模式时才会参与匹配。助手还提供问候和引导补充信息的回复。语料参考KunStyle的表达规则创作，采用短句、追问和具体建议，不代表真人发言。

## 从源码运行

准备Git、Python3和[.nvmrc](.nvmrc)指定的Node.js24.18.0。请使用12以下版本的npm安装依赖，项目不支持Yarn。

依赖包含Electron和原生模块。Windows需要Visual Studio 2022的C++构建工具、ATL、Spectre库及Windows SDK。macOS需要Xcode Command Line Tools。其他系统依赖参考[Code - OSS构建说明](https://github.com/microsoft/vscode/wiki/How-to-Contribute)。构建Rust CLI另需Rust工具链。

```bash
git clone https://github.com/Deer603/KunCode.git
cd KunCode
npm ci
npm run compile
```

依赖安装和首次启动需要下载npm包、Electron及内置扩展。编译完成后，在仓库根目录按平台选择启动命令。

| 平台 | 启动命令 |
| --- | --- |
| Windows PowerShell | `.\scripts\code.bat` |
| macOS/Linux | `./scripts/code.sh` |

持续开发时，在一个终端运行`npm run watch`，在另一个终端启动应用。`compile`和`watch`处理编辑器客户端及仓库中的扩展。当前工程不包含上游Copilot扩展源码。

## 构建Windows安装包

在Windows上准备好[源码运行](#从源码运行)所需的构建环境，然后在仓库根目录依次执行以下命令。

```powershell
npm ci
npm run download-builtin-extensions
npm run gulp vscode-win32-x64-min
npm run gulp vscode-win32-x64-user-setup
```

发行构建会生成编辑器客户端、内置扩展与Electron应用，再使用Inno Setup制作安装程序。应用目录位于仓库同级的`VSCode-win32-x64`，安装包输出到`.build/win32-x64/user-setup/KunCode-Windows-x64-2.0.0.exe`。安装器使用KunCode名称与603发布者信息，支持安装、覆盖升级与卸载。

主程序、快捷方式与工作区文件使用水豚应用图标，安装器和安装向导使用带蓝色箭头的水豚图标，Windows卸载列表使用红叉水豚图标。Inno Setup生成的卸载EXE与安装EXE共享图标。品牌图标源文件位于[resources/kuncode/](resources/kuncode/)。Mac应用与DMG使用同一份水豚ICNS，Linux打包也使用水豚图标。

其他平台的打包任务可通过`npm run gulp -- --tasks-simple`查看。

## 构建macOS安装包

在macOS上准备好[源码运行](#从源码运行)所需的构建环境，然后在仓库根目录安装依赖并下载内置扩展。

```bash
npm ci
npm run download-builtin-extensions
```

构建适用于Apple Silicon的安装包。

```bash
npm run gulp vscode-darwin-arm64-min
./scripts/package-macos.sh arm64
```

构建适用于Intel处理器的安装包。

```bash
npm run gulp vscode-darwin-x64-min
./scripts/package-macos.sh x64
```

打包脚本默认选择本机架构，也可传入`arm64`或`x64`。在Apple Silicon上构建Intel版时必须使用`x64`参数，避免把已有arm64应用再次打包。内置扩展下载可以复用，原生依赖需要与目标架构一致。

在Apple Silicon上交叉构建Intel版时，首次准备x64依赖可使用`npm_config_arch=x64 npm ci`，再执行上述x64构建与打包命令。仅切换gulp任务不会自动把已有arm64原生模块改为x64。切回arm64开发前，应重新准备arm64依赖。

| 架构 | 应用输出（仓库同级） | 桌面安装包 |
| --- | --- | --- |
| Apple Silicon（arm64） | `VSCode-darwin-arm64/KunCode.app` | `KunCode-macOS-arm64-2.0.0.pkg` |
| Intel（x64） | `VSCode-darwin-x64/KunCode.app` | `KunCode-macOS-x64-2.0.0.pkg` |

脚本使用macOS自带的`productbuild`，仅打包构建后的应用。单架构安装包不标记为Universal。默认生成未签名、未经公证的PKG。正式签名与公证需要自己的Developer ID证书和Apple公证凭据。

## 语料维护

语料入口是[manifest.json](extensions/kuncode-kunkun-ai/corpus/manifest.json)，主题文件位于`extensions/kuncode-kunkun-ai/corpus/topics/`。每条包含具体触发短语、回复正文、场景类别、表达模式和回应动作。

```json
{
  "cat": "课堂跟进",
  "keys": ["上课听不懂", "课上跟不上"],
  "text": "卡在定义还是例题？",
  "mode": "chat",
  "action": "question"
}
```

新增内容应对应一个实际场景，使用原创短句，避免把不同触发词机械组合成大量重复回复。`mode`可用`chat`、`explain`或`coach`。`action`可用`question`、`support`、`judge`、`plan`、`explain`或`react`。新主题需要登记到manifest的`sources`，教练角色内容使用`coach`。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `src/` | 编辑器核心 |
| `extensions/` | 内置扩展与困困AI |
| `build/` | 正式构建和安装包脚本 |
| `scripts/` | 开发启动与辅助入口 |
| `cli/` | Rust CLI工程 |
| `resources/kuncode/` | 品牌、图标与安装资源 |
| `product.json` | 应用身份、扩展市场与产品配置 |

构建输出、依赖、本地缓存和根目录安装包由`.gitignore`排除，发行文件放到Releases。`build/`中的正式脚本、锁文件与品牌素材属于源码，应保留在版本控制中。

## 参与贡献

欢迎通过[Issues](https://github.com/Deer603/KunCode/issues)反馈问题和建议，也欢迎补充具体场景语料。参与代码贡献前请阅读[CONTRIBUTING.md](CONTRIBUTING.md)，沿用现有工程规范和产品身份。

## 致谢与许可证

KunCode基于[Code - OSS](https://github.com/microsoft/vscode)定制，主体采用[MIT License](LICENSE.txt)，保留上游版权与许可声明。第三方组件请同时参考[ThirdPartyNotices.txt](ThirdPartyNotices.txt)及组件各自的许可。KunStyle规则仅作为原创语料的写作参考，技能包与私人聊天材料不随安装包分发。

KunCode是由603维护的独立项目，与Microsoft没有隶属、赞助或官方合作关系。Microsoft、Visual Studio Code及其他商标归其各自权利人所有。
