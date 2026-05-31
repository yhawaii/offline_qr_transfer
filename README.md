# Offline QR Transfer — 断网传输

[English](README.en.md) | 中文

Offline QR Transfer（断网传输）是一个纯静态网页应用，通过 QR 码在设备间传输文件——无需任何网络连接。专为断网环境设计，数据永不经过互联网。


## 特性

- **零网络依赖** — 纯物理光路传输，数据不经过任何网络
- **零安装** — 浏览器直接打开 HTML 文件即用
- **完整性保障** — CRC32 分片校验 + 文件哈希验证
- **容错传输** — 循环发送，漏扫自动补齐
- **高效编码** — 500 字节分片，无 UTF-8 膨胀

## 使用方式

### 发送端
1. 打开 `generator.html`
2. 选择文件
3. 点击 "Start Transfer"
4. QR 码循环显示，直到手动停止

### 接收端
1. 打开 `scanner.html`
2. 点击 "Start Receiver"
3. 摄像头对准发送端屏幕
4. 分片网格实时显示进度
5. 传输完成自动下载

## 快速开始

```bash
git clone https://github.com/yhawaii/offline_qr_transfer.git
cd offline_qr_transfer

# 直接打开 HTML 文件
open generator.html  # 发送端
open scanner.html    # 接收端

# 或使用本地服务器
npx serve .
```

## 技术原理

```
发送端                          接收端
─────────────────────────────────────────────
文件 → gzip压缩 → 分块          摄像头 → 扫描QR → 解码
    → CRC32校验 → Base64            → 收集分片 → 校验
    → 循环显示QR码                   → 解压 → 下载
```

## 测试传输

1. 在一台设备/浏览器中打开 `scanner.html`，点击 "Start Receiver"
2. 在另一台设备/浏览器中打开 `generator.html`，选择文件，点击 "Start Transfer"
3. 将接收端摄像头对准发送端的 QR 码
4. 接收端显示分片网格进度，漏扫的分片会在下一轮自动补齐
5. 传输完成后验证文件哈希，自动下载

## 文件大小支持

QR 码版本 40 纠错等级 M 最大约 2953 字节二进制数据。500 字节分块经 Base64 编码后约 670 字符，安全范围。配合 gzip 压缩和循环发送机制，支持数 MB 文件传输（耗时较长）。

## 适用场景

- 隔离服务器、断网环境的配置文件传输
- 现场演示、客户拜访时的临时文件传输
- 隐私敏感文件传输（不经过云端）
- 网络中断时的应急备份

## 技术栈

- **Vue 3** — UI 框架（Composition API）
- **QRCode.js** — QR 码生成
- **zbar-wasm** — QR 码扫描（WebAssembly）
- **pako** — gzip 压缩/解压
- **Tailwind CSS** — 样式

## 许可证

MIT License — 详见 [LICENSE](LICENSE)

## 致谢

- [Vue.js](https://vuejs.org/)
- [pako](https://github.com/nodeca/pako)
- [qrcode.js](https://github.com/davidshimjs/qrcodejs)
- [zbar-wasm](https://github.com/undecaf/zbar-wasm)