# MoonLibSync 0.7.2 / 0.7.0：设计与使用

`0.7.0`–`0.7.2` 在 100% 保持 `0.1.0`–`0.6.1` 全部公开 API、CLI 命令与退出码、Schema 1/2/3 格式及根包与 `crypto/` 零 `allow-experimental-packages` / 零新增第三方依赖的前提下（`0.7.2` 升级锁定工具链至 `moonc v1.0.0-rc1+3c0520448`，完成 `#non_exhaustive` 匹配、迭代栈安全 JSON 深度检查、`Buffer::write_bytesview` 与 `foreign_library` `#export_name` 四目标零警告适配），围绕“零服务端静态增量拉取、零中间文件 Delta 合并、多接收方加密/阈值多签与并发工程化”交付 5 组差异化能力与防错加固：
- **静态 HTTP `Range` (`zsync`) 增量规划与拉取（[range_sync.mbt](../range_sync.mbt)、[cmd/moonlibsync/range_cli.mbt](../cmd/moonlibsync/range_cli.mbt)）**：纯核心提供零 IO `RangeFetchOptions`、`ByteRange`、`plan_range_fetch`、`apply_range_fetch` 与 `encode_range_plan_json`（Schema 3 `moonlibsync-range-plan`）；Native CLI `range-plan` / `fetch-sync` 在 `0.7.1` 中为每次远端拉取强制重算 `.sig` 块级摘要校验（即使不传 `--verify-sig` / `--verify-bundle` 也不允许静默写出脏文件），并支持有界安全 HTTP `3xx` 重定向（最多 5 跳，禁止 `https:// -> http://` 降级与非 HTTP scheme）。
- **标准 `librsync 0x72730236` 多代 Delta 链零中间合并（[compose_delta.mbt](../compose_delta.mbt)）**：提供 `compose_deltas` / `compose_delta_chain` 与 CLI `compose-delta`，直接将 `v1 -> v2 + v2 -> v3` 代数合成单跳直达补丁，无需中间数据载荷。
- **X25519 多接收方信封（`MLSENC02`）与 Ed25519 Keyring `M-of-N` 阈值仲裁（[crypto/x25519_envelope.mbt](../crypto/x25519_envelope.mbt)、[crypto/keyring.mbt](../crypto/keyring.mbt)）**：复用锁定 `mooncrypt@0.4.5` 的 `kex/x25519` 与 `kdf/hkdf`，提供 1–64 接收方 `MLSENC02` 规范公钥校验（`u < p`）信封与支持吊销列表（`<= 64` 受信任密钥 / `<= 256` 吊销 ID）的 `TrustKeyring` + `SignatureBundle` 多签仲裁，并新增 CLI `x25519-keygen`、`keyring-init`、`sign-combine`、`verify-quorum` 与 `dir-apply`/`fetch-sync --verify-bundle`。
- **有界 Zlib / Raw DEFLATE、确定性 `--jobs N` 并发与 `DirMetadata`（[compress/zlib.mbt](../compress/zlib.mbt)、[dir_metadata.mbt](../dir_metadata.mbt)）**：新增 RFC 1950 Zlib 与 RFC 1951 Raw DEFLATE 编码/有界解压（CLI `--format gzip|zlib|deflate`），`dir-*` 支持 1..=64 `@async.all` 确定性并发（`--jobs N`）与 `--meta-out`/`--meta`（空目录及非 Windows `0o700` 可执行位重建，伴随清单交叉校验且位于签名载荷摘要之外）。
- **Web Studio 0.7.2（37 导出 Web Worker 工作台）与 JS/TS SDK（[js/README.md](../js/README.md)）**：扩展至 37 项 ESM 导出与 33 个零 `any` 强类型方法，补齐 HTTP `Range` 模拟器 / CORS 实网 `206` 拉取（全 `.sig` 重算验证）、Delta 链合并、Zlib 实验室、X25519 多接收方与 `2-of-3` Keyring 吊销实验，并覆盖三端 CLI 参数与示例统一修正（CLI 总计 **35 条子命令**）。

下文保留 `0.6.0`–`0.1.0` 历史设计归属。

---

# MoonLibSync 0.6.0：设计与使用

0.6.0 在 100% 保持 `0.1.0`–`0.5.0` 公开 API、CLI 命令与退出码、Schema 1/2/3 格式及根库零 `allow-experimental-packages` / 零新增第三方依赖的前提下，补齐 7 项生产级安全、算法与体验能力：
- **纯零 IO 密码学子包 `YKDshaxing/moonlibsync/crypto`（[crypto/ed25519.mbt](../crypto/ed25519.mbt)、[crypto/aead.mbt](../crypto/aead.mbt)）**：复用已锁定 `mooncrypt@0.4.5`，跨 `native` / `js` / `wasm-gc` 提供 RFC 8032 严格点校验 Ed25519 发布者签名（Schema 4 `moonlibsync-signature`）与 `MLSENC01` 流式分块 ChaCha20-Poly1305/Argon2id AEAD 加密封装（`SealEncoder` / `SealDecoder`）。
- **双 BLAKE2 `librsync` Profile（[rollsum.mbt](../rollsum.mbt)）**：在原有 `0x72730147`（Rabin-Karp + BLAKE2b）之外补齐 `0x72730137`（`RS_BLAKE2_SIG_MAGIC` Rollsum + BLAKE2b），贯通一次性与流式签名/差分/清单全链路。
- **目录重命名/移动 0 字节复用与反向回滚（[dir_sync.mbt](../dir_sync.mbt)、[api.mbt](../api.mbt)）**：新增 `DirPlanOptions { detect_moves }`、`CopyFromBasis`（0 字节载荷）、`UpdateDeltaFrom`（跨路径增量）、`parse_dir_exclude_file`（`.moonlibsyncignore`）、`create_reverse_delta` / `create_reverse_delta_auto` 及 CLI `dir-apply --save-rollback`。
- **CLI 28 条子命令补齐**：新增 `keygen`、`sign`、`verify`、`seal`、`unseal`、`reverse-delta`、`inspect-bundle`、`completions`，以及 `--profile`、`--detect-moves`、`--exclude-from`、`--verify-sig`/`--verify-key`、`--save-rollback`。
- **Web Studio 0.6.0 与 JS/TS SDK `@ykdshaxing/moonlibsync@0.6.0`**：27 项 JS ESM 导出、零依赖 **Web Worker** 后台引擎（[examples/web-demo/worker.js](../examples/web-demo/worker.js)）、热力图 Literal 字节 Hex/UTF-8 透视、浏览器端 `.mbundle.gz` 打包解包验真、Ed25519 & AEAD `.menc` 交互安全实验室，以及严格零 `any` TypeScript SDK（[js/index.js](../js/index.js)、[js/index.d.ts](../js/index.d.ts)）。

下文保留 0.5.0 / 0.4.0 / 0.3.2 / 0.3.1 / 0.2.0 / 0.1.0 历史设计归属。

---

# MoonLibSync 0.5.0：设计与使用

0.5.0 在 100% 保持 `0.3.x` / `0.4.0` 公开 API、CLI 命令与退出码、Schema 1/2/3 清单、标准 `librsync` (`0x72730147` / `0x72730236`) 互操作、`Limits::default()` 及根包零 `allow-experimental-packages` 的前提下，新增六项端到端能力：
- **单文件确定性目录归档容器 `MLSBDL01`（[bundle_archive.mbt](../bundle_archive.mbt)）**：纯零 IO 确定性容器格式（`.mbundle`），支持一次性编解码与流式 Sans-IO `BundleArchiveDecoder`，在 Native CLI `dir-pack` / `dir-apply` 中支持 `--archive` 与 `--archive --gzip`（单流 RFC 1952 `.mbundle.gz`）。
- **目录完整性巡检与前置过滤（[dir_sync.mbt](../dir_sync.mbt)、[docs/dir-sync.md](dir-sync.md)）**：新增 `match_dir_exclude`、`verify_dir_snapshot`、`DirVerifyReport`（Schema 3 `kind: "moonlibsync-dir-verify"`）及第 20 条 CLI 子命令 `dir-verify`，并为 `dir-snapshot` / `dir-pack` / `dir-verify` 增加可重复前置剪枝 `--exclude PATTERN`。
- **CLI stderr 节流实时进度条（[cmd/moonlibsync/progress.mbt](../cmd/moonlibsync/progress.mbt)）**：在全部 15 条流式/传输子命令上支持 `--progress`，按 `@async.now()` 约 150 ms 节流输出字节、百分比、MiB/s 与 ETA 至 `stderr`，严格保证零 `stdout` 污染。
- **5 标签页纯 JS Web Studio 升级（[examples/web-demo/](../examples/web-demo/index.html)）**：扩展至 17 个 MoonBit JS ES Module 导出，新增 **Delta 块复用热力图**、**多块长对比图表（`auto` / `256` / `512` / `2048` / `4096`）**、**独立角色在线 `rdiff` 工具**（自动识别 `.delta.gz` + 可选 Schema 1/2 manifest 校验）、**通用产物剖析器**（`.sig` / `.delta` / `.delta.gz` / `.mbundle` / Schema 1/2/3 JSON）及目录标签页的 `dir-verify` / `--exclude` 交互，并修复中英文顶栏按钮对齐。
- **独立零运行依赖 JS/TS SDK（[js/](../js/README.md)，`@ykdshaxing/moonlibsync`）**：提供 Node.js 与现代浏览器通用的 ES Module 封装（`js/index.js`）、严格零 `any` 类型声明（`js/index.d.ts`）、发布打包脚本（`js/build-dist.mjs`）与端到端测试（`js/test-sdk.mjs`）。

下文保留 0.4.0 / 0.3.2 / 0.3.1 / 0.2.0 / 0.1.0 历史设计归属。

---

# MoonLibSync 0.4.0：设计与使用

0.4.0 在完全保持 0.3.x 公开 API、CLI 命令与退出码、schema 1/2 清单、标准 `librsync` (`0x72730147` / `0x72730236`) 互操作与 `Limits::default()` 100% 向前兼容的前提下，实现五项主要扩展：
- **Sans-IO 步进式解码与流式 SHA-256（[stream_patch.mbt](../stream_patch.mbt)、[sha256.mbt](../sha256.mbt)）**：`PatchDecoder`（含 `new`、`new_format_only`、`step`、`feed_inspect`）把 `COPY` 区间拉取与只读格式预检抽象成无 IO 状态机，`PatchApplier` 内部复用之；`Sha256Hasher` 封装 `mooncrypt@0.4.5` 的 `@sha2.Hasher` 提供 O(1) 内存流式 SHA-256。
- **Native CLI 全链路 `--streaming` 64 KiB 大文件管线**：覆盖全部 15 条适用命令（`signature`、`delta`、`patch`、`basis-info`、`make-manifest`、`patch-verified`、`inspect-delta`、`check-patch`、`make-transfer-manifest`、`apply-update`、`compress`、`decompress`、`dir-signatures`、`dir-pack`、`dir-apply`），完整支持 >64 MiB 大文件流式生成、清单制作、只读预检与单趟校验恢复。
- **纯核心零 IO 目录快照、规划与增量分发包（Schema 3，[dir_sync.mbt](../dir_sync.mbt)、[docs/dir-sync.md](dir-sync.md)）**：提供 `DirLimits`、严格 POSIX 路径与大小写折叠冲突防线、`DirSnapshot` / `DirSyncPlan` / `DirSignatureIndex` / `DirBundleManifest` 与五条 CLI 命令（`dir-snapshot`、`dir-plan`、`dir-signatures`、`dir-pack`、`dir-apply`），采用父目录临时暂存目录事务性发布，拒绝所有符号链接且绝不改动 `BASIS_DIR`。
- **独立纯零 IO 压缩子包 `compress/`（[compress/gzip.mbt](../compress/gzip.mbt)）与 CLI `compress` / `decompress`**：封装锁定标准库 `moonbitlang/core/compress/{gzip,flate}`（根库 `YKDshaxing/moonlibsync` 保持零 `allow-experimental-packages`），提供跨三目标有界单流 RFC 1952 Gzip 压缩/流式解压、防解压炸弹（`LimitExceeded`）与严格尾随数据拒绝（`TrailingData`）。
- **静态浏览器 Demo 升级（[examples/web-demo/index.html](../examples/web-demo/index.html)）与 GitHub Pages 部署（[.github/workflows/pages.yml](../.github/workflows/pages.yml)）**：通过 `moon build examples/web-demo --target js` 编译标准 JS ES Module，零后端支持 `.sig` / `.delta` / `.delta.gz` / 恢复文件下载与 `<input webkitdirectory>` 浏览器端 Schema 3 目录对比。

下文保留 0.3.2 / 0.3.1 / 0.2.0 / 0.1.0 历史设计归属。

---

# MoonLibSync 0.3.2：设计与使用

0.3.2 在保持 0.3.0 / 0.3.1 全部公开 API、CLI 命令与退出码、schema1/schema2 格式、错误优先级、`Limits::default()` 与标准 `librsync` (`0x72730147` / `0x72730236`) 互操作性 100% 兼容的基础上，新增：
- **O(1) 弱校验开放定址哈希索引与 Pending Literal Run**：`SignatureIndex` 新增 `O(n)` 空间、`<= 0.50` 装载因子的开放定址快速过滤表（保留弱校验与原块序号最小确定的严格次序），`scan_signature_delta` 引入基于整型区间的 Pending Literal Run 与延迟窗口切片（仅弱命中时生成 `BytesView` 并算一次 BLAKE2b）；配套 `MatchWork` v2 计量同步更新于 [matching.md](matching.md) 与 [resources.md](resources.md)。
- **零 IO 分块流式状态机（Native / JS / Wasm-GC）**：公开 `SignatureHasher`（基于 `@blake2.Hasher` 的增量哈希，O(1) 摘要状态）、`DeltaScanner`（复用 `PreparedSignature`、O(`block_len`) 滑动窗口 + 64 KiB Pending Literal 刷出）与 `BasisReader` trait + `PatchApplier`（逐字节状态机，UInt64 越界预检 + 64 KiB 分块 COPY + `errdefer` 失效保护），详见 [examples/streaming/main.mbt](../examples/streaming/main.mbt) 与 [examples/streaming/run-node.mjs](../examples/streaming/run-node.mjs)。
- **CLI 增强（12 子命令 + 可选预算覆盖）**：新增只读检查子命令 `inspect-manifest MANIFEST [--json] [LIMITS]` 与全部 9 项 `--max-*` `Limits` 覆盖参数（详见 [cli.md](cli.md)）。

下文保留 0.3.1 / 0.2.0 / 0.1.0 历史设计归属。

---

# MoonLibSync 0.3.1：设计与使用

0.3.1 在保持 0.3.0 全部公开 API、CLI 语义、schema1/schema2 格式、错误优先级、默认 `Limits` 及 `MatchWork` 计量完全兼容的基础上，提供：
- 零破坏内部性能优化：`inspect_signature` O(1) 零记录分配、`RabinKarp` 快速幂/无乘子单次弱校验、`SignatureIndex` 连续 `sorted_weaks` 缓存友好二分查找，以及 `patch`/`encode_delta`/`write_signature_record` 批量 `blit` 内存拷贝；
- `PreparedSignature::summary()`（O(1) 读取已准备签名元数据）与 `PreparedSignature::plan_update(new_bytes, options, limits)`（复用索引直接规划 Delta/Full 负载）。

0.3.0 阶段的自动块长与更新规划设计见 [自动块长](auto-block.md)、[更新规划](updates.md) 与 [0.3.0 发布记录](release-0.3.0.md)。下文保留 0.2.0 与 0.1.0 历史设计归属。

---

# MoonLibSync 0.2.0：设计与使用

自0.2.0提供三项检查API、PreparedSignature准备/复用、两种清单的制作/解析/编码、verified_patch和对应九条CLI命令。公开类型/错误、默认参数/预算、检查JSON schema1、清单schema1及严格解析/文件提交边界均冻结，详见[本版发布记录](release-0.2.0.md)。当前元数据和CLI版本为0.2.0；上传/注册表验证是否完成以该记录的实际状态为准。

check_patch不认证内容身份；清单制作不证明恢复结果；verified_patch仅实际核验OLD、DELTA和结果，不实际核验缺席的SIG。清单必须可信，无发布者认证。全量缓冲、无稳定总耗时优势和Windows NTFS / Linux ext4 / DrvFS边界不变。

下面按Commit保留的“尚未发布/开发源码/留待后续”均描述当时阶段状态，不是0.2.0能力限制；现行入口与调用语义沿用相应实现章节。

---

# 字节库使用与设计

## Commit 21：格式外完整性清单

新增FileDigest、BasisInfo、UpdateManifest、独立ManifestError及六项create/parse/encode入口，详情见[清单契约与实际JSON](manifests.md)。底层SHA-256显式调用固定mooncrypt0.4.5的Sha256；接收端重建并比较OLD/SIG关联，发送端只持有info/SIG/NEW/DELTA，验证SIG长度/摘要及DELTA完整格式、声明basis范围、预计输出长度，不获取OLD。

严格UTF-8、无BOM、完整JSON、重复键拒绝、两层容器与64KiB/16字段边界由固定core与受限适配完成；公开数据在编码/消费时重验。标准SIG/DELTA原字节、END、原SyncError、Limits及PreparedSignature的封装/独立预算不改，三个检查CLI的JSON schema也不改。在Commit21阶段尚无受校验入口；同长度但内容错误的合法delta仍可能制作清单。Commit22现已补充实际恢复校验，见下节。SHA完整性不提供发布者认证，需要可信清单来源。20项新测试进入原三目标矩阵，性能结果保留Commit20原测量与源码归属，不重测换SHA。新增API仅为开发源码，尚未发布。

## Commit 20：复用生成

开发方法 `PreparedSignature::delta(self, new_bytes: Bytes, limits: Limits) -> Bytes raise SyncError` 直接把原索引交给 scan_signature_delta，共用匹配、EOF收缩、稳定候选、literal/COPY合并及最短编码。没有重新解析、编码签名、排序或复制索引/摘要，不读取 basis；对象继续不透明，不缓存新字节或输出。原一次性 delta 未修改，仍在非空路径用同一个预算覆盖索引、扫描、候选和指令建设，空新文件行为不变。

每次调用顺序固定：①Limits.validate（全部字段）；②真实原签名字节数预算；③块长预算；④记录数预算；⑤new字节预算；⑥预计输出字节预算；⑦delta至少5字节；⑧创建本次MatchWork；⑨空目标编码标准空delta，非空进入共享扫描器。格式和表示范围在准备时已受检，不读取已不存在的原始签名。资源不足返回LimitExceeded，非法配置先返回InvalidOptions；合法max_old_bytes不推断不可见basis范围，也不误限复用。

prepare预算与每次生成预算相互独立；每次生成内部所有窗口、EOF、摘要、比较、指令合并及容量增长仍共用一个余额。空目标通过当前限制后可用零扫描预算。失败丢弃本次扫描器与累积器，不退款、不回退全量literal，不改变对象、上次结果或另一个对象。多个存活对象仍各有驻留存储；交错调用验证不等于多线程安全，也不认证旧文件身份。

完整可编译消费者为 [examples/prepared/main.mbt](../examples/prepared/main.mbt)，包仅导入根库：prepare一次，对 `!ABCDEFGHIJKLMN\x00\x80\xff` 与 `ABCDEFG!HIJKLMN\x00\x80\xff` 两个独立目标分别生成、patch及比较，并与一次性字节结果核对，每份COPY至少14字节。`moon run examples/prepared --target native`（或js/wasm-gc）实际执行该源码；已有basic示例保持不变。

新增10项库测试在原127项基础上共137项，包含编辑、全异、重复块、短尾移到中间、严格当前限制和A成功/A失败/B成功/A再成功。单记录强摘要16字节样例：准备成本3，扫描成本30（窗口4+调度1+二分1+组存在1+摘要4+候选1+比较16+追加/容量2），原一次性仍为33。白盒以原索引/记录/顺序引用及余额验证复用，结合方法实际调用路径确认不建索引；不以耗时作为复用证明。三目标外部编译探针保留封装检查。上游和有限计时证据见[复用基准](benchmarks-prepared.md)。注册表0.1.0不含新方法，本笔不进入Commit21。下文Commit19的未实现项属于当时范围。

## Commit 19：不透明签名准备

开发源码新增 `prepare_signature(signature_bytes: Bytes, limits: Limits) -> PreparedSignature raise SyncError`；这是准备操作，不是增量生成或签名真实性认证。外部包能接收、持有和传递对象，但不能构造对象、访问记录/排序/摘要数组，也没有 setter。生成的接口为 `pub struct PreparedSignature { // private fields }`，仅新增该类型与一个函数；原六项操作与检查CLI不变。

准备顺序固定：验证全部 Limits → 完整 parse_signature → 创建本次 MatchWork → 现有 build_signature_index → 返回完整对象。签名字节、profile、字段、对齐、表示范围、块长、记录数及名义偏移检查沿用原优先级。实际适用 max_signature_bytes、max_signature_records、max_block_bytes、max_match_work；其他合法但不适用限制为零不会误限准备。空签名允许零工作预算；非空索引先预收3n，再逐比较/写入计量。解析记录可能在索引预算不足前已分配，不是“零预算零分配”。

对象只保留真实输入字节数和 SignatureIndex。后者拥有完整 Signature（magic、块长、摘要长、全部记录及各自拥有的摘要Bytes）与最终序号数组；不保留原始签名缓冲、排序临时数组、第二份强摘要索引、basis、文件句柄、MatchWork、扫描窗口或全局缓存。字段不可由外部访问，现有内部查询仅只读访问；GC所有权保持跨函数生命周期，不用悬空视图或裸指针。多个对象各自保留这些存储，并非免费共享缓存；只读封装不构成线程安全承诺。

原始输入字节数与索引中块长/记录数等信息足以在 Commit 20 重新检查每次调用的适用 Limits，防止宽松准备绕过严格调用。届时每次扫描需新建独立状态和工作预算，不重复收费未执行的索引建设；**本笔尚未提供 PreparedSignature::delta**，没有复用生成结果或加速结论。原一次性 delta 仍走原共享索引/扫描/指令工作预算路径，未改成调用 prepare。

prepared_test.mbt 的5项公开测试与 prepared_wbtest.mbt 的7项白盒测试，覆盖封装后的持有、完整错误顺序、独立推导的预算边界、稳定序号、6442450941 的名义偏移、跨作用域查询、多对象及失败后独立性、16个上游夹具完整块与短尾。没有将查询白盒帮助函数开放成公共接口。该能力只在开发源码，注册表0.1.0不含它，不改发布版本元数据或旧基准。下文 Commit 18/17 的未完成项保留各阶段历史归属。

## Commit 18：检查 CLI

当前开发源码将下列三项检查 API 接到正式 Native CLI，命令为 inspect-signature、inspect-delta、check-patch，支持人类文本及 schema_version=1 JSON；详见[CLI 契约](cli.md#commit-18开发源码检查命令)。核心公开接口与 Commit 17 完全一致。检查计划不携带输出路径，不走写文件准备/提交；check-patch 持有 OLD 只读句柄、仅查询种类/大小，读取 DELTA 后调用公开预检并复核 OLD 大小。所有检查成功后才格式化/写出，stdout 写失败传播为非零。Int64 直接格式化为十进制字符串，不经过浮点。

注册表0.1.0只有原三个文件命令；新增 CLI 尚未发布，元数据版本不改。本笔到 Commit 18 为止，不实现 PreparedSignature、清单或后续阶段。下文 Commit 17 中“JSON CLI 留待 Commit 18”为该阶段的历史边界。

## Commit 17：开发源码只读检查

注册表 0.1.0 的公开操作仍为 `signature`、`delta`、`patch`。下列三项仅在当前开发源码可用，属于拟定 0.2.0 阶段；不修改发布版本元数据，不代表新版本已经发布。

| 入口 | 输入 | 返回（字段均不可变） |
| --- | --- | --- |
| `inspect_signature` | `Bytes, Limits` | `SignatureSummary`：`magic: UInt32`；`block_len, strong_sum_len, record_count, signature_bytes: Int64` |
| `inspect_delta` | `Bytes, Limits` | `DeltaSummary`：`delta_bytes, instruction_count, literal_commands, copy_commands, literal_bytes, copy_bytes, output_bytes: Int64` |
| `check_patch` | `basis_len: Int64, Bytes, Limits` | `PatchCheck`：`basis_bytes: Int64, summary: DeltaSummary` |

三项均 `raise SyncError`，每次先验证所有 Limits 字段。`inspect_signature` 完整复用签名解析器：签名字节预算、完整头部/profile、参数、记录对齐、数值与记录预算，错误顺序不变。只支持 RK+BLAKE2 `0x72730147`；12 字节头部的记录数为零。签名没有实际 basis 长度、真实尾块长度或文件身份信息；检查不计算摘要。

`inspect_delta` 完整解析后统计：全部 literal 编码、16 种 COPY 宽度、合法非最短编码、输入/指令/输出预算以及严格 END/尾随策略均沿用原解析器。END 不计指令；literal 内的零字节按 payload 消费。指令数为 literal 与 COPY 数之和，输出字节为两者字节之和；空 delta 为5字节、其余统计为零。高位 UInt64 offset 只涉及格式，在没有 basis 的检查中不返回范围错误。

`check_patch` 固定顺序为：Limits 验证 → 负长度 `InvalidOptions("basis_len")` → basis 预算 `LimitExceeded` → 完整 delta 解析 → 共用 `patch_size` 的所有 COPY 范围及输出长度预检 → 摘要。范围在 UInt64 域检查 `offset <= basis_len && length <= basis_len - offset`，不先做加法或窄化。完整解析错误优先于合法前缀中的坏 COPY；零长度/巨大长度遵循原解析错误顺序。通过仅证明长度范围，不能证明恢复内容、旧文件身份或文件系统能提交。

新入口不调用 patch，不创建虚拟 basis，不分配恢复输出。解析仍分配有界记录、摘要副本或指令元数据；这不等于零分配或常量内存。返回值不保留输入视图或指令数组。公开调用及独立字段预期见 `inspect_test.mbt`，随完整根包测试在 Native/JS/Wasm-GC 编译运行；`inspect_wbtest.mbt` 覆盖29个原 opcode 向量、16个参考夹具与共用预检帮助函数。JSON CLI 留待 Commit 18。

## Commit 15 功能冻结历史

本记录冻结 Commit 14 已实现的执行行为，Commit 15 只增加测量工具和文档，不修改核心执行代码。0.1.0提供本页三项字节API和Native单文件CLI；实际发布/注册表消费证据按[发布验收](release.md)核对，功能冻结本身不是上传证明。

## 从源码调用

先按根 README 克隆源码、选择固定工具链并执行 `moon update`。随包提供的可运行源码示例为 `examples/basic`，其 `moon.pkg` 仅导入 `"YKDshaxing/moonlibsync" @lib`，注册表消费者声明目标版本后，仍须独立核对下载的实际版本与内容。在源码工作区新增消费者包时沿用这个导入；模块名来自根 moon.mod。工具链固定不等于已验证所有更高版本。

以下完整 `main.mbt` 与仓库内已实际编译运行的 [basic示例](../examples/basic/main.mbt) 一致，使用该包的 `moon.pkg`（仅导入公开根库）。从根目录运行 `moon run examples/basic --target native`，也分别运行js与wasm-gc；没有另提供未经执行的新示例。

```moonbit
// SPDX-License-Identifier: LGPL-2.1-or-later

///|
// The sender has no basis argument or filesystem access.
fn sender(
  remote_signature : Bytes,
  new_bytes : Bytes,
) -> Bytes raise @lib.SyncError {
  @lib.delta(remote_signature, new_bytes, @lib.Limits::default())
}

///|
fn main {
  let old = Bytes::makei(512, i => (0x10 + i / 64).to_byte())
  let new_bytes = old[0:256].to_owned() + b"\x00\x80\xff" + old[256:].to_owned()
  let limits = @lib.Limits::default()
  let remote_signature = @lib.signature(
    old,
    { block_len: 64, strong_sum_len: 32, },
    limits,
  ) catch {
    _ => abort("BASIC_SIGNATURE_FAILED")
  }
  let encoded = sender(remote_signature, new_bytes) catch {
    _ => abort("BASIC_GENERATION_FAILED")
  }
  let restored = @lib.patch(old, encoded, limits) catch {
    _ => abort("BASIC_PATCH_FAILED")
  }
  let expected = new_bytes
  guard restored == expected else {
    println("BASIC_RESTORE_MISMATCH")
    abort("BASIC_RESTORE_MISMATCH")
  }
  guard encoded.length() < new_bytes.length() else { abort("BASIC_DELTA_SIZE") }
  let alphabet = "0123456789abcdef"
  let mut hex = ""
  for byte in encoded {
    let value = byte.to_int()
    let high = value >> 4
    let low = value & 15
    hex = hex +
      alphabet[high:high + 1].to_owned() +
      alphabet[low:low + 1].to_owned()
  }
  println(
    "old_bytes=\{old.length()} new_bytes=\{new_bytes.length()} signature_bytes=\{remote_signature.length()} delta_bytes=\{encoded.length()}",
  )
  println("delta_hex=\{hex}")
  println("restored_equal=true")
}
```

三个函数均返回新的 `Bytes`，并 `raise SyncError`；调用方必须传播或处理错误。输入为已存在的完整字节串，不是文件名或流。发送端函数只接收 `remote_signature` 和 `new_bytes`，不访问 old。接收端保留 old，并最终验证 restored 与预期内容或外部可信整文件摘要相等。

| 公开入口 | 输入与返回 | 主要失败条件 |
| --- | --- | --- |
| signature | basis、SignatureOptions、Limits → 标准签名Bytes | 非法选项、整数/集合表示、basis/签名/记录/块预算 |
| delta | 标准签名、new、Limits → 标准delta Bytes | 签名格式/profile、new及预计输出、指令/delta/共享匹配工作预算 |
| patch | basis、delta、Limits → 恢复Bytes | 完整解析、END、COPY范围、basis及输出预算 |

`SignatureOptions` 两个 Int64 字段：`block_len` 默认2048，`strong_sum_len` 默认32（支持1–32）。块长受 `max_block_bytes` 约束，0从不表示自动选择。强摘要先计算 **BLAKE2b 输出长度32**，再截取前s字节；既不是 BLAKE2b-512 截断，也不是将摘要参数改为s。短摘要有更高碰撞风险，默认32也不认证 basis 身份。

`SyncError` 固定为 `InvalidOptions(String)`、`UnsupportedSignatureProfile`、`TruncatedInput`、`InvalidSignature`、`InvalidDelta`、`InvalidOpcode`、`IntegerOutOfRange`、`CopyOutOfBounds`、`TrailingData`、`LimitExceeded`。配置先验证；各阶段格式、资源及范围检查顺序以 [资源契约](resources.md) 为准，不承诺将不同坏输入统一映射到一个错误。失败不返回半成品，也不会污染下次独立调用。

## 格式、匹配与恢复

签名头为大端 magic `0x72730147`、块长、摘要长度，随后是 weak u32 与s字节强摘要记录；没有文件总长、尾块实际长度、文件身份或整文件认证。只支持 RK+BLAKE2 profile；其他已知组合明确返回 UnsupportedSignatureProfile。尾块签名按真实字节计算，不补零。

索引只排序记录号，按弱校验、原始块序号稳定排序。扫描使用Rabin–Karp，弱候选存在时才计算当前窗口一次强摘要，逐候选确认；选择第一个匹配的块序号。重复内容因此可能反复选择 basis 的低偏移块，产生多个不能合并的COPY，不承诺最少指令、最小delta或最优速度。只有 basis 偏移连续的相邻COPY才合并。

窗口开始取 min(block_len, remaining)。未命中且还有新字节时rotate；到EOF后逐字节rollout收缩窗口，可匹配签名中未知长度的尾块。签名没有尾长，候选匹配确认的只是**当前真实窗口长度的摘要**，不能凭记录数推断实际 basis 长度。delta 生成不持有 basis；最终 patch 仍须按真实 basis 长度检查所有COPY。

delta magic `0x72730236`；解析覆盖标准 literal、COPY、END及1/2/4/8字节参数宽度。编码选最短适用宽度，不要求与rdiff输出逐字节相同。必须完整END，END后任何尾随数据拒绝；零长度数据指令、非法opcode、截断、无符号溢出及超限均明确失败。

COPY始终从原始 basis 读取，不从正在增长的恢复输出读取。patch先完整解析，再验证每个区间和最终大小，才分配恢复缓冲。标准格式不认证“这是正确的旧文件”；错误但同样长的 basis 可能恢复出错误内容，应用必须维护身份和外部完整性/真实性验证。

## 资源、文件与目标

九项 Limits 的默认值、单位、收费时机及适用操作列于 [资源契约](resources.md)。一次delta共享一个工作账本：索引、候选、摘要输入字节、扫描及指令容量增长均在相关动作前收费；超限失败，不退回不收费的全literal。逻辑工作单位不是CPU周期、总时间或总堆上限。

全量缓冲API在入口前已持有输入；签名记录/摘要副本、排序数组、命令容量及literal视图、输出缓冲和转换副本可能同时存活，视图还可能保活整个输入。没有测量堆峰值或制造OOM，不承诺OOM可恢复，也不将单个64MiB输入上限等同于进程64MiB。

核心已验证 Native／JS／Wasm-GC。文件功能隔离在正式 Native CLI，语法、实际 `.exe` 产物、严格参数与退出码见 [CLI说明](cli.md)。文件成功流程包含有界读、临时CreateNew、完整写、文件sync、关闭、无覆盖提交；与rdiff进程的文件保证不同。Windows/NTFS、Linux/ext4是已验证正向边界；DrvFS不支持无覆盖提交时明确失败并清理，不回退覆盖。文件sync不保证父目录/断电持久化，父目录与输入需稳定可信。

## 与已有项目的交集

2026-11-09 重新读取 [moon-sync-delta README](https://github.com/niuniu513-ask/moon-sync-delta/blob/main/README.md)（Git blob `dadc91b71b36bad983d97c34766ce2f7a6a21d2b`）。其文档描述0.2远端签名生成标准VCDIFF、复用moon_vcdiff解码和SHA-256元数据；这与本项目的远端签名/滚动匹配应用存在交集。这里只确认文档内容，没有运行其实现、验证其发布或作者认可。

本项目差异是直接读写指定librsync签名/delta格式，并以固定librsync2.3.4真实rdiff做双向交换；不为标准字节添加私有身份封装。不能据此声称远端签名差分在MoonBit中为空白或性能普遍更优。规划中的 `yangxixi00/moon_vcdiff` 以及上述README链接的 `yangxixi00/moon-vcdiff` 本次读取均返回404，无法独立确认其当前仓库能力；不把旧调研当作本次验证。项目间格式、能力和许可应以各自实际来源为准。

有限成本与数据量实测见 [基准](benchmarks.md)；本笔冻结范围及 Commit 16 交付条件见 [兼容性记录](compatibility.md#commit-15首版功能冻结)。

## Commit 22：受校验恢复

新增verified_patch及三条清单文件命令，完整调用、拒绝顺序和两端流程见[清单说明](manifests.md#commit-22受校验应用与文件流程)。一次parse_delta得到的命令数组同时用于patch_size与execute_patch_commands；普通patch也复用该复制器。每条COPY仅引用basis，未增加第二份指令解释器。预计长度先核对再分配；最终摘要失败只丢弃内部恢复Bytes，调用者和CLI均拿不到可提交输出。公开数据可自行构造，故每次消费重新验证所有描述符；没有SIG文件时仅验证signature元数据。完整性相对于可信清单成立，不含认证协议。9项新增库测试进入既有三目标矩阵，新增示例也按三目标运行；新能力仍未发布。

## Commit 23：阶段 A 组合验证（开发源码）

新功能按标准字节差分、只读检查/长度预检、可复用索引、格式外清单、校验后返回/提交五层组合。独立计划实际执行两种SIG来源、三种delta生成与三种恢复，共504路径；Prepared对象在同一Native进程处理多目标，发送阶段无OLD参数且实际移除OLD。公开API和运行库执行代码不变。完整输入计划与消费入口见[阶段A说明](../tests/stage-a/README.md)。

候选消费使用明确本地workspace替换，不是注册表消费。复用未观察到稳定总耗时优势，仍为全量缓冲；本笔不重新计时、不改写0.1.0历史发布证据。Commit24的版本决定、冻结、最终包/许可证审计、发布SHA/CI绑定、Mooncakes新版本发布及无替换注册表消费仍待后续，不创建标签或Release。

## Commit 25：显式参数推荐（开发源码）

新增纯长度 API `recommend_block_len(Int64,Int64,Limits)`：先推荐实际数字块长，再交给原signature。原signature不隐式推荐，默认2048/32与校验顺序不变。策略只做有界Int64整数计算，不读取basis、不摘要、不建索引。完整policy v1、错误顺序、非2次幂上限的可行性和可运行示例见[自动块长](auto-block.md)。CLI用私有Explicit/Auto类型，在原有界读取完成后根据实际Bytes长度调用；SIG只含实际数字，不引入协议或JSON/清单字段。此入口仅阶段B开发源码具备，注册表0.2.0不含。
