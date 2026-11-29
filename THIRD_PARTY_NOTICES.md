# 第三方声明

Commit21补充：固定mooncrypt0.4.5的hash/sha2现直接用于SHA-256（显式Kind::Sha256），实际源文件src/hash/sha2/sha2.mbt保留Copyright 2026 Leo Cheng / Apache-2.0，未复制或改写算法；不采用其他32字节摘要替代。固定MoonBit core的json与encoding/utf8用于受限严格解析，原Apache-2.0及NOTICE完整保留。Python hashlib/json仅用于独立测试预期，不链接进核心。新增manifest/sha256胶合层按项目LGPL-2.1-or-later声明，不改依赖锁或既有许可文本；详见SOURCES.md的本笔来源记录。

本项目原创文件的 LGPL-2.1-or-later 声明不适用于第三方作品及其许可文本。下载的源码和工具链保存在忽略目录中；以下是已采用的依赖和实际调用范围。

| 作品 | 版本 | 原始声明 | 用途 |
| --- | --- | --- | --- |
| moonbitstack/mooncrypt | 0.4.5 | Copyright 2026 Leo Cheng；Apache-2.0 | `hash/blake2`、`hash/sha2`、`sign/ed25519`、`aead/chachapoly`、`kdf/argon2`、`kex/x25519`、`kdf/hkdf` 与 `spec` 纯 MoonBit 密码原语 |
| moonbitstack/moonbase | 0.4.2 | Copyright 2026 Leo Cheng；Apache-2.0 | 模块依赖闭包；不代表全包测试通过 |
| moonbitstack/moondate | 0.1.0 | Copyright 2026 Leo Cheng；Apache-2.0 | 模块依赖闭包 |
| moonbitstack/moonrand | 0.1.0 | Copyright 2026 Leo Cheng；Apache-2.0 | 模块依赖闭包 |
| moonbitlang/core | 1.0.0-rc1+3c0520448 | International Digital Economy Academy 等贡献者；Apache-2.0，详见原始 NOTICE | 工具链配套标准库（含 `json`、`encoding/utf8`、`compress/{gzip,zlib,flate}`）与 Native `async/{fs,http,stdio}` |
| librsync | v2.3.4 / e364852674780e43d578e4239128ff7014190ed3 | 保留上游 COPYING 中 LGPL v2.1 文本 | 读取 librsync.h、readsums.c 核对签名布局与 magic；无 C 代码移植或链接 |

完整 Apache-2.0 文本见 `licenses/Apache-2.0.txt`，core 的原始声明见 `licenses/MoonBit-core-LICENSE` 与 `licenses/MoonBit-core-NOTICE`。本仓库没有分发 mooncrypt 实现副本或工具链二进制，也没有修改依赖源码的版权头。所有固定包的许可证和压缩包校验值还记录在 `dependencies.lock.json` 中。

`moonbitlang/x@0.5.7` 在调查中安装并检查过文件 API，但最终未采用：固定工具链的 `core/async/fs`、`core/env`、`core/async/stdio` 已提供本笔所需能力。它不属于本模块最终依赖闭包。

Python hashlib 只作为开发阶段独立向量来源，不复制其实现或链接 Python 到 MoonBit 核心；许可证与算法参考链接见 `SOURCES.md`。没有用 C librsync FFI 替代核心。

Commit 2 的格式参考包括 `src/readsums.c`，其头部保留 Martin Pool、Andrew Tridgell 的版权及 LGPL-2.1-or-later 声明；本项目仅据此核对格式事实，受检整数与内部解析器独立实现，没有复制上游状态机或覆盖其版权。固定文件链接与实际使用程度见 `SOURCES.md` 的 Commit 2 记录。

Commit 3 在忽略目录构建固定 librsync 源码，保留 LGPL-2.1-or-later 声明。内置 src/blake2/blake2b-ref.c 为 Samuel Neves 2012 作品，原声明可选 CC0、OpenSSL、Apache-2.0，本参考路径保留 Apache-2.0 选择与来源；未复制其实现到MoonBit核心。完整许可证文本已在 licenses/Apache-2.0.txt 保存。夹具输入为本项目自有规则数据，参考输出可追溯至 manifest 的固定源码和命令。

Commit 4 将固定librsync src/rabinkarp.h的标量状态公式移植至MoonBit，保留Copyright (C) 2019 Donovan Baarda；固定测试向量保留tests/rabinkarp_test.c的Copyright (C) 2003 Donovan Baarda。许可均为LGPL-2.1-or-later，完整文本保存在COPYING.LESSER / COPYING；未重标为MIT，未移植展开循环或性能表。

Commit 5新增原创适配胶合层，BLAKE2实现仍属于mooncrypt 0.4.5，保留Apache-2.0声明，未冒称自行移植。固定librsync checksum.c的LGPL-2.1-or-later参数语义仅供参考，原版权为Martin Pool、Andrew Tridgell、Paul Mackerras；相关完整许可已保留。Python hashlib仅用于离线独立向量，不复制其实现到核心。

Commit 6仅新增原创签名生成胶合层、预算预检、公开配置和参考适配工具，采用项目LGPL-2.1-or-later；复用依赖及弱校验的原声明不变，没有新增第三方实现或运行依赖。固定rdiff只在参考验证中消费签名，未把其delta/patch链接或移植到核心。

Commit 8 依据固定 librsync prototab.c、patch.c、netint.c、emit.c 核对 opcode、大端参数及 COPY 顺序，原创 MoonBit 编解码器不复制 C 状态机。原声明分别为 Martin Pool / Donovan Baarda、Martin Pool、Martin Pool / Andrew Tridgell、Martin Pool，均 LGPL-2.1-or-later；年份、固定文件链接和使用程度见 SOURCES.md 的 Commit 8 记录，完整许可见 COPYING.LESSER / COPYING。手写 opcode 数据和预算策略为本项目新增，无新增第三方运行依赖或许可证替换。

Commit 10 核对固定librsync src/delta.c的扫描、EOF和连续COPY语义，保留Martin Pool (2000, 2001)、Donovan Baarda (2003)及LGPL-2.1-or-later来源声明，完整许可见COPYING.LESSER / COPYING，固定链接及使用程度见SOURCES.md。新增全缓冲扫描、预算与合并胶合层为独立MoonBit实现，不复制C流式状态机；既有Rabin–Karp移植和mooncrypt摘要的原声明不变，无新增第三方运行依赖。

Commit 11仅扩展原创测试适配、Python互操作编排与确定性输入，不新增第三方实现或运行依赖；继续使用固定librsync参考工具，保留其原版权和LGPL-2.1-or-later声明及既有完整许可。标准格式参考与既有MoonBit/摘要依赖归属不变，未将第三方实现改标为本项目原创。矩阵、种子和数据来源见SOURCES.md及tests/interop/README.md。

Commit 13原创Native CLI通过固定MoonBit core公开文件/路径/参数/stderr接口和原三项字节API工作，无第三方代码移植或新增运行依赖。核对的core runtime/fs.c原Copyright 2025 International Digital Economy Academy、Apache-2.0，既有core许可证及NOTICE完整保留；后端实际使用程度与来源见SOURCES.md。不将测试权限工具或无覆盖提交包装冒称为本项目实现了操作系统文件系统。

Commit15新增原创有限基准工具和固定输入计划，采用项目LGPL-2.1-or-later；只调用Python标准库生成与计时，不复制其实现，不新增MoonBit运行依赖。固定rdiff只作Linux Native外部参考，原librsync/BLAKE2来源、声明及完整许可保留不变。相关项目README仅用于核对生态定位，未复制其实现或声称认可。功能冻结及源码来源说明不等于已完成实际分发包义务审计；该审计保留给Commit16。

## Commit 16 分发检查及消费者

新增发布审计/独立消费者模板为本项目原创LGPL-2.1-or-later代码，复用既有严格delta检查器，仅调用公开API；不复制算法实现或引入第三方运行依赖。正式归档保留完整GPL/LGPL、core Apache许可证/NOTICE、来源/第三方说明及原移植版权；既有自有输入、参考输出和手写opcode数据仍与完整测试/生成来源一起交付。固定rdiff和工具链二进制、依赖缓存、凭据、构建/测量产物不入包。各实际成员的内容/许可归属在release审计索引中逐项记录，第三方许可证不统一改标。

## 0.2.0阶段A来源与分发

阶段A检查/Prepared索引封装/完整性清单/受校验补丁及其原创适配、测试、消费者与发布版本布线均为本项目LGPL-2.1-or-later胶合和验证代码，没有新增算法移植。SHA-256显式调用固定mooncrypt0.4.5/hash/sha2的Sha256，JSON/UTF8使用固定MoonBit core；原Rabin–Karp/librsync、BLAKE2及core版权声明保持。mooncrypt0.4.5、moonbase0.4.2、moondate0.1.0、moonrand0.1.0均为Apache-2.0，实际归档哈希/闭包见dependencies.lock.json，依赖源码各自保留LICENSE，模块包不捆绑缓存或参考工具。完整Apache文本、core LICENSE/NOTICE及GPL/LGPL文本随包保留；逐成员来源与许可范围由本版实际包审计记录。未把第三方实现或许可改标为本项目原创。

## 0.3.0–0.7.2 增量来源与许可说明

- **`0.3.0`–`0.5.0`（流式引擎、目录同步、有界 Gzip 与 Web/JS SDK）**：`SignatureHasher`、`DeltaScanner`、`PatchDecoder`、`Sha256Hasher`、`dir_sync.mbt`、`bundle_archive.mbt`、`cmd/moonlibsync/` 与 `examples/web-demo/` / `js/` 均为本项目原创 LGPL-2.1-or-later 代码；`YKDshaxing/moonlibsync/compress`（`compress/gzip.mbt`）显式调用已锁定 `moonbitlang/core` 的 `compress/gzip`（原 Apache-2.0 与 `licenses/MoonBit-core-NOTICE` 保留），根包保持零 `allow-experimental-packages` 且无 npm 运行依赖。
- **`0.6.0`–`0.6.1`（Rollsum、Ed25519、AEAD 与 `0.10.22` 工具链对齐）**：`rollsum.mbt` 依据固定 `librsync e364852674780e43d578e4239128ff7014190ed3` 的 `src/rollsum.{h,c}` 实现标量 Rollsum 并保留 Martin Pool / Donovan Baarda 的 LGPL-2.1-or-later 原声明；`crypto/`（Ed25519 发布者签名、`MLSENC01` AEAD）仅显式调用已锁定 `mooncrypt@0.4.5` 的 `sign/ed25519`、`aead/chachapoly`、`kdf/argon2`、`hash/sha2` 与 `spec`（Apache-2.0），`toolchain.lock.json` 曾于 `0.6.1` 升级至官方 `0.10.22+124d61d05` 并核对 `MoonBit-core-{LICENSE,NOTICE}` 一致。
- **`0.7.0`–`0.7.2`（HTTP `Range`、Delta 合并、X25519 信封、Keyring 仲裁、`Zlib/Deflate`、`--jobs`/`DirMetadata`、`fetch-sync` 红队强化与 `MoonBit 1.0.0-rc1` 工具链升级）**：`range_sync.mbt`、`compose_delta.mbt`、`dir_metadata.mbt`、`crypto/{x25519_envelope,keyring}.mbt`、`compress/zlib.mbt`、`cmd/moonlibsync/range_cli.mbt` 与 `examples/web-demo/` / `js/` 均为本项目原创 LGPL-2.1-or-later 代码；仅显式调用已锁定 `mooncrypt@0.4.5`（`kex/x25519`、`kdf/hkdf`）及已锁定 `1.0.0-rc1+3c0520448` `core`（`compress/zlib`、`compress/flate`、`async/http` 与 `@async.all`，并核对 `MoonBit-core-{LICENSE,NOTICE}` 逐字节一致），无任何新增第三方依赖、C FFI 或实验特性开关（详细清单与版本链接见 [SOURCES.md](SOURCES.md)）。
