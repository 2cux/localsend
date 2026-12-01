# LocalFlow 项目开发规范

版本 1.0。项目当前处于阶段 0（技术验证）。本文定义后续开发任务的背景、约束和验收标准。收到用户明确的启动指令后执行阶段 0，提交验证报告后等待用户确认，再进入阶段 1。

## 项目目标与工作方式

LocalFlow 是 Windows 与 Android 之间的局域网文件传输工具，目标是双向传输文件、文件夹、文字和剪贴板内容。Windows 使用轻量的独立 EXE，Android 第一版通过浏览器访问。产品运行时无需互联网、账号或云服务，全部前端资源随程序打包，文件只在本地设备和局域网内流动。禁止使用公网 STUN/TURN、第三方中转、CDN、远程字体、远程图片和远程 API。

- 用户负责项目决策。开发代理负责架构设计、实现、测试、排查和性能优化。优先保证实际功能、稳定性、安全性与可维护性。
- 每次开发前检查 Git 和当前代码，阅读 `AGENTS.md`、`README.md` 和相关架构文档。说明当前阶段、待解决的问题、方案、预计修改的文件与验证方式。
- 按模块逐步实现。遇到技术障碍时先定位原因，再根据证据提出替代方案。核心架构和阶段范围的调整需由用户确认。技术选型变化要说明依据。
- 运行实际构建、单元测试与必要的集成测试。使用运行时检测和真实设备验证浏览器 API，把未实测的项目明确记录为待验证。
- 交付时列出实现内容、修改文件、采用的技术、实际测试结果、未解决的问题和下一步建议。核心功能应有测试，重要协议应有文档。

## Context7 文档查询

<!-- context7 -->
用户询问库、框架、SDK、API、CLI 工具或云服务时，用 Context7 MCP 查询当前文档。覆盖 API 语法、配置、版本迁移、库特定问题排查、安装与 CLI 用法。即使熟悉 React、Next.js、Prisma、Express、Tailwind、Django 或 Spring Boot 等技术，也要查询。库文档优先使用 Context7。重构、从零编写脚本、业务逻辑排查、代码审查和一般编程概念不调用 Context7。

1. 调用 `resolve-library-id`，传入官方库名和用户问题。使用官方拼写，例如 `Next.js`、`Customer.io` 或 `Three.js`。
2. 按精确名称匹配、描述相关性、代码片段数量、来源信誉和基准评分选择结果。优先考虑高或中等信誉的来源及更高评分。用户指定版本时使用对应版本的库 ID。
3. 调用 `query-docs`，提供选中的库 ID 和用户的完整问题。
4. 根据查到的文档回答。
<!-- context7 -->

## 核心架构

采用 Windows Go 本地服务、Vue 3 浏览器前端、WebSocket 信令、HTTP 流式传输和 WebRTC DataChannel。根据两端能力和传输方向选用 HTTP 或 WebRTC。

- **Windows 服务**使用 Go `net/http`，通过 `embed` 将前端静态资源编入 EXE。负责 HTTP/HTTPS、WebSocket 信令、在线设备与会话、加入链接和二维码、设备授权、上传与下载、临时文件与任务、连接生命周期、本地 CA 与服务器证书。
- **浏览器前端**使用 Vue 3、TypeScript、Vite、Tailwind CSS 和 Pinia。按组件、视图、服务、状态、Worker 和类型拆分。负责设备连接、文件选择和收发、传输进度与历史、文字和剪贴板、能力检测、权限和异常处理。
- **WebSocket**只承载设备上下线、状态、SDP Offer/Answer、ICE Candidate、任务元数据和控制消息。文件内容走 HTTP 或 WebRTC DataChannel。
- **HTTP/HTTPS**用于 Windows 服务直接接收文件或作为发送设备提供下载。Android 向 Windows 上传时，Go 流式写盘并校验。Windows 向 Android 发送时，先验证浏览器之间的 WebRTC 直传。Android 的大文件保存能力不足时，可以在 Windows 本机暂存后交给浏览器原生下载。界面与文档应准确标注所用模式。暂存文件在传输完成或过期后清理。
- **WebRTC**用于浏览器之间直接传输。使用原生 `RTCPeerConnection`、`RTCDataChannel` 和 `iceServers: []`，经 LocalFlow 本地 WebSocket 交换信令。验证最终选中的 ICE 候选对，要求使用局域网可达的 `host` 候选。连接失败时说明原因。全部传输路径限定在局域网内。

### 推荐目录

```text
backend/
  cmd/localflow/
  internal/{server,signaling,discovery,transfer,httptransfer,webrtc,security,certificate,config}/
  go.mod
frontend/
  src/{components,views,stores,workers,types}/
  src/services/{http,webrtc,signaling,transfer,clipboard}/
  public/
  package.json
docs/{architecture,protocol,security,certificate,testing}.md
scripts/
AGENTS.md
README.md
```

可根据验证结果调整目录，保持职责边界清晰。使用 Go testing、Vitest、Playwright 和真实设备覆盖各层。控制依赖规模，准备可离线构建和运行的依赖与资源。

## 参考项目

- **LocalSend**。研究 HTTP 上传和下载、流式读写、增量 SHA-256、WebRTC DataChannel、有界异步队列、传输缓冲区、设备证书、身份认证和局域网发现。从 `packages/core/src/http/server/common/save.rs`、`packages/core/src/webrtc/webrtc.rs`、`packages/core/src/model/transfer.rs` 开始，核对当前仓库的实际路径与实现。[LocalSend 源码](https://github.com/localsend/localsend)
- **PairDrop**。研究浏览器 WebRTC、WebSocket 信令、文件分块、接收端分区确认、本地 HTTPS CA、File System Access API、OPFS、Web Worker 和大文件优化。核查主分支是否仍将多个数据块累积到内存后合成 Blob。逐项核实以下 Issue 和 PR 的状态、合并分支与发布情况。[PairDrop 源码](https://github.com/schlagmichdoch/PairDrop) · [network.js](https://github.com/schlagmichdoch/PairDrop/blob/master/public/scripts/network.js) · [Issue #120](https://github.com/schlagmichdoch/PairDrop/issues/120) · [PR #267](https://github.com/schlagmichdoch/PairDrop/pull/267) · [PR #509](https://github.com/schlagmichdoch/PairDrop/pull/509) · [PR #523](https://github.com/schlagmichdoch/PairDrop/pull/523) · [PR #525](https://github.com/schlagmichdoch/PairDrop/pull/525)
- 借鉴技术设计前核实实现。采用第三方代码或依赖前检查许可证、许可条件和兼容性。

## HTTPS 与本地 CA

- 首次启动时检查并生成持久化 Root CA，后续复用同一 CA。CA 私钥留在 Windows 本机，限制访问权限。对外只导出公钥证书，并显示 CA 指纹供用户核验。
- 由该 CA 为 HTTPS 服务签发叶子证书。SAN 覆盖实际访问的局域网 IP 或主机名，设置正确的有效期和用途。IP 或主机名变化时重新签发叶子证书。
- 提供 Android 安装并信任 CA 的说明。使用真实 Android 设备上的 Chrome 确认 HTTPS 证书信任，并运行时检测 `window.isSecureContext`、`navigator.clipboard`、File System Access API、Service Worker 和 OPFS。Windows 的浏览器结果单独记录。
- HTTP 兼容模式保留基础设备加入、上传和下载。限制不必要的远程访问，对安全上下文 API 提供降级。明确显示 HTTP 无 TLS 加密，PIN 和令牌仅用于访问授权。

## 传输协议与大文件

### HTTP 上传与续传

- 浏览器按流或有界切片提交二进制内容。Go 使用 `io.CopyBuffer` 或等效的有界缓冲流式写入临时文件，增量计算 SHA-256。验证字节数、摘要和写入结果后，原子重命名到目标目录。
- 检查文件名和相对路径，防止目录穿越。检查大小、磁盘空间、并发和超时，处理连接中断、取消、失败回滚与过期清理。
- 采用类似 tus 的偏移量协议。任务元数据包含 `transferId`、`fileName`、`fileSize`、`fileHash`、`uploadedOffset`、`totalChunks`、`transferStatus`。服务端创建任务并生成 ID，客户端先查询已确认偏移量，按指定范围读取和上传，服务端成功写入后返回新偏移量。
- 连接中断时保留可恢复任务的元数据和临时文件。重连后按服务端确认的偏移量继续，完成后验证完整大小和 SHA-256。明确偏移量确认对应的持久化级别。承诺断电恢复前须验证 `fsync` 与元数据持久化的一致性。

### HTTP 下载

- 支持 `Range`、`ETag`、`Content-Length`、`Content-Disposition` 和失败处理。优先使用浏览器原生下载管理器，避免仅为显示进度而将文件整块读为 Blob。
- 验证 Android Chrome 的原生下载、失败和恢复行为。将服务端处理 Range 请求与浏览器实际恢复的结果分别记录。

### WebRTC 分块与恢复

- 使用二进制分块以及有序、可靠的 DataChannel。初始块大小在 16–64 KB 间实测，按协商得到的 `maxMessageSize` 调整。
- 使用 `bufferedAmount`、`bufferedAmountLowThreshold` 和高低水位控制发送缓冲，限制在途数据窗口与接收队列。发送端缓冲量只反映发送队列状态。
- 接收端成功写入选定存储后发送应用层 ACK，确认实际保存的偏移量。发送端按确认窗口继续，断开重连后从双方确认且能恢复的偏移量继续。
- 大文件分块读写并增量计算 SHA-256。全部文件传输须验证实际大小、SHA-256 和接收端写入结果。禁止 Base64 传文件和将整个大文件加载到 JavaScript 内存。

### 浏览器接收端存储

运行时探测实际可用的 API。优先使用 File System Access API，其次使用 OPFS 与 Web Worker，再考虑经过验证的流式存储。小文件允许在明确的大小上限内使用 Blob。

使用 OPFS 时，在 Worker 中流式写入，限制并发，检查容量配额并处理浏览器存储清理。验证从浏览器私有存储导出为用户可见文件的路径。缺少可靠大文件保存能力时，明确展示支持上限。可使用 IndexedDB 保存与恢复相关的状态。

## 会话、发现与安全

- 第一版由 Windows 本地服务协调会话。服务生成随机会话 ID 和加入令牌。Android 通过二维码或手动 IP 加入，通过 WebSocket 注册，其他设备实时收到上下线状态并可发起传输。
- 设备信息包含 `deviceId`、`deviceName`、`platform`、`online`、`connectedAt` 和 `sessionId`。浏览器第一版使用二维码与手动入口。mDNS 或 UDP Multicast 发现可由后续的原生端实现。
- 随机生成会话令牌。二维码加入令牌有有效期，优先一次性使用。接收文件前要求用户确认，只有授权设备可以写入。连接结束后清理临时授权。
- 限制监听范围、连接数、并发、文件大小和不必要的网络暴露。防范 CSRF、DNS Rebinding 和恶意 Origin 请求。安全校验文件名与相对路径，接收的文件由用户自行打开。
- WebRTC DataChannel 使用原生 DTLS 加密。设备身份验证、会话授权和接收确认由应用层负责。
- 正确处理错误、部分写入、重试与并发。所有临时文件都要有清理机制。关键操作应有日志，避免记录令牌、CA 私钥等敏感信息。

## 产品功能与界面

| 产品迭代 | 目标能力 |
| --- | --- |
| 核心功能 | Windows 本地服务、Android 浏览器加入、二维码、设备列表、上传、下载、文本发送、接收确认、进度、速度和取消 |
| 高级传输 | 多文件、文件夹、大文件流式传输、HTTP 续传、WebRTC 大文件、SHA-256、传输历史和多任务管理 |
| 体验完善 | 手动发送剪贴板、接收后复制文字、本地 HTTPS、证书引导、设备信任、断线恢复、Windows 托盘和开机启动 |
| 长期扩展 | Android 原生端、系统分享菜单、后台传输、自动发现、自动剪贴板同步和更多平台 |

界面应简洁、克制，适配 Windows 桌面浏览器和 Android 移动浏览器，优先确保移动触控体验。

- **首页**展示 LocalFlow Logo、当前设备名称、局域网状态、二维码、在线设备及文件和文字发送入口。
- **设备列表**展示设备名称、类型、在线状态与连接状态。
- **发送**展示文件列表、大小、目标设备、进度、速度与剩余时间，并提供暂停、继续和取消。
- **接收**展示发送设备、文件名称、数量与大小，提供接受和拒绝。
- **传输历史**记录文件名称、大小、方向、时间和状态。

## 开发阶段

| 阶段 | 范围 |
| --- | --- |
| 0 技术验证 | 使用最小 Go 服务与 Vue 测试页验证关键路径，提交技术验证报告 |
| 1 基础架构 | Go 项目、Vue 项目、静态资源嵌入、本地服务、基础页面和 Windows EXE 编译 |
| 2 设备连接 | 二维码、会话、设备注册、设备列表、WebSocket 信令、WebRTC 连接和设备上下线 |
| 3 HTTP 传输 | 上传、下载、流式读写、进度、速度、取消和 SHA-256 |
| 4 WebRTC 传输 | DataChannel、二进制分块、发送流控、接收 ACK、有界队列、保存适配和断开处理 |
| 5 高级功能 | 多文件、文件夹、续传、剪贴板、文字、历史和多设备 |
| 6 产品化 | 独立 EXE、HTTPS CA、托盘、开机启动、防火墙适配、异常恢复和完整离线测试 |

### 阶段 0 的执行与交付

收到启动指令后，按以下顺序执行。阶段 0 的实现范围以验证所需的最小服务、测试页与协议为限。完整界面、系统托盘、剪贴板、文件夹传输和复杂设备管理进入相应的后续阶段。

1. 检查 Go、Node.js 和 npm 版本及工作区现状，制定具体实施计划。
2. 阅读 LocalSend 和 PairDrop 当前相关源码，核实指定 Issue 和 PR 的实际状态。
3. 建立最小 Go 服务和 Vue 测试页，实现本地 WebSocket 信令。
4. 实现并验证 Android → Windows 的 HTTP 流式上传和 Windows → Android 的 HTTP 流式下载，覆盖文件完整性与续传。
5. 验证本地 HTTPS CA，并在真实 Android Chrome 上检查证书信任、安全上下文及浏览器能力。
6. 实现无公网 STUN/TURN 的最小 WebRTC 双向传输，检查实际选中的 ICE 候选对。
7. 在保留局域网的完全断网环境中运行，测试 10 MB、100 MB 并尝试 1 GB 文件。记录速度、耗时、内存、CPU、完整性与失败情况。
8. 提交验证报告。报告包含技术架构验证、分方向的 HTTP 与 WebRTC 可靠性对比、Android HTTPS 和大文件保存能力、内存比较、断网连接与抓包结果、断点续传、当前风险和下一阶段建议。注明测试条件及尚未验证的结论。

## 测试与验收

- 浏览器至少覆盖 Windows Chrome、Windows Edge、真实设备上的 Android Chrome，并检测其他 Android 浏览器的兼容性。
- 网络场景覆盖正常 Wi-Fi、保留局域网并断开互联网、手机热点、2.4 GHz、5 GHz、路由器设备隔离、Windows 防火墙限制、网络切换与临时断连。
- 文件规模覆盖 1 MB、10 MB、100 MB、500 MB 和 1 GB，按设备能力执行。每次记录大小、方向、协议、速度、耗时、峰值内存、SHA-256、成功或失败、重试和恢复情况。阶段 0 额外记录 CPU。
- 使用 Wireshark 或等效工具抓包，核实没有公网 STUN/TURN、没有公网文件中转、没有运行时远程 API，且文件数据只在本地网络传输。离线结论须由断网实测和抓包支持。
- 阶段 0 报告应逐项回答两个方向各自哪种方式更可靠、Android 能否可靠保存大文件、本地 CA 能否在目标设备工作、WebRTC 能否断网直连、哪种方式内存占用更低，以及大文件能否续传。记录设备、环境、数据和局限，完成后等待用户确认。
