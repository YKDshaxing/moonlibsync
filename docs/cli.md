# MoonLibSync 0.7.3 / 0.7.0 Native 单文件 CLI 手册

0.7.0–0.7.3 在 100% 保持 0.1.0–0.6.1 全部 **28 条子命令**、参数语法、Schema 1–4 格式、退出码（`0` 成功 / `2` 用法 / `1` 文件/网络/校验/核心/加密错误）及无覆盖原子发布兼容的基础上，新增 **7 条子命令（总计 35 条）** 与多项传输/并发/目录/红队安全强化（`0.7.2` 升级锁定工具链至 `moonc v1.0.0-rc1+3c0520448`、`moon 0.1.20261126`；`0.7.3` 补齐每次请求显式 `Accept-Encoding: identity`、初始 URL 规范化、大小写无关 `Content-Range` 与 `dir-apply --save-rollback` 反向预算对称及签名超限回退）：

1. **静态 HTTP `Range` (`zsync`) 增量规划与拉取（`cmd/moonlibsync/range_cli.mbt`）**：
   - `moonlibsync range-plan TARGET_SIG TARGET_LEN BASIS [-o PLAN.json] [--merge-gap BYTES] [--max-ranges N] [--json] [--progress] [LIMITS]`：零网络规划最小 RFC 9110 `bytes=` 区间清单（Schema 3 `moonlibsync-range-plan`；默认 `merge-gap 4096`、`max-ranges 256`）。
   - `moonlibsync fetch-sync URL --basis OLD (--sig FILE | --sig-url URL) -o OUT [--target-length N] [--merge-gap BYTES] [--max-ranges N] [--verify-sig SIG_FILE --verify-key PUB_KEY... | --verify-bundle BUNDLE.json --keyring KEYRING.json] [--json] [--progress] [LIMITS]`：通过 `moonbitlang/core/async/http` 执行 `HEAD` 长度探测与有界 `206 Partial Content` 分片下载（先按 `min(max_new_bytes, max_output_bytes)` 限流、`60 s` 单次请求超时、有界安全 `3xx` 重定向至多 5 跳且禁止 `https:// -> http://` 降级与非 HTTP scheme、强制 `identity` `Content-Encoding` 与严格规范 `Content-Range` 校验；`0.7.1` 起重建完成后无论是否指定 `--verify-sig` / `--verify-bundle` 均强制重算并核对远端 `.sig` 块级摘要，再执行可选密码学验签与原子 `sync` + `rename(replace=false)` 提交）。

2. **多代 `librsync 0x72730236` Delta 链无中间合并（`compose-delta`）**：
   - `moonlibsync compose-delta DELTA1 DELTA2 [DELTA3...] -o OUT.delta [--json] [--progress] [LIMITS]`：无需旧/中/新三份数据实体，代数压缩串联补丁为直达单跳标准 `0x72730236` delta。

3. **X25519 多接收方信封（`MLSENC02`）与 Ed25519 Keyring `M-of-N` 阈值仲裁多签（`cmd/moonlibsync/crypto_cli.mbt`）**：
   - `moonlibsync x25519-keygen -o SECRET_OUT [--pub-out PUB_OUT] [--json]`：生成 32 字节 X25519 密钥对（64 位小写 hex + `\n`，无覆盖原子输出）。
   - `moonlibsync seal` 新增 Repeatable `--recipient PUB_HEX_OR_FILE`（切换至 `MLSENC02` 多接收方 X25519 + HKDF-SHA256 信封，不支持 `--streaming`），`unseal` 新增 `--recipient-key SECRET_FILE`。
   - `moonlibsync keyring-init --trust PUB_HEX_OR_FILE [--trust ...] [--revoke KEY_ID...] --quorum M -o KEYRING.json [--json]`：构造并原子保存 Schema 4 `TrustKeyring`（最多 64 个公钥、256 个吊销 ID）。
   - `moonlibsync sign-combine SIG1.json [SIG2.json...] -o BUNDLE.json [--json]`：将多份 Schema 4 `PublisherSignature` 合成单一 `SignatureBundle`。
   - `moonlibsync verify-quorum PAYLOAD BUNDLE.json --keyring KEYRING.json [--json] [--streaming] [--progress] [LIMITS]`：按 `TrustKeyring` 核验 `M-of-N` 阈值与吊销状态；`dir-apply --archive` 与 `fetch-sync` 同步支持 `--verify-bundle BUNDLE.json --keyring KEYRING.json`。

4. **有界 Zlib / Raw DEFLATE、`--jobs N` 并发目录、与 `--meta-out`/`--meta` 边界**：
   - `compress` 与 `decompress` 新增 `--format gzip|zlib|deflate`（默认 `gzip`）。
   - `dir-snapshot`、`dir-verify`、`dir-signatures` 与 `dir-pack` 新增 `--jobs N`（`1..=64`，默认 `1`，基于 `@async.all` 保持输出顺序 100% 确定性）。
   - `dir-snapshot` 新增 `--meta-out META.json`，`dir-apply` 新增 `--meta META.json`：记录与重建空目录（不含仅含 `--exclude` 排除文件的非空目录），非 Windows 主机在重检常规文件后以 `0o700` 恢复 `+x` 权限并做清单交叉路径冲突校验；**安全提示**：`--meta` 伴随文件位于 `.mbundle` `--verify-sig` / `--verify-bundle` 摘要之外。
   - CLI 输入与红队加固：64-hex 字面量 Ed25519/X25519 公私钥优先于当前目录同名文件；空主机 `http(s)://` URL 返回退出码 `2`；`zsh` 自动补全以 `if (( $+functions[compdef] )); then ...` 防护。

```text
moonlibsync range-plan TARGET_SIG TARGET_LEN BASIS [-o PLAN.json] [--merge-gap BYTES] [--max-ranges N] [--json] [--progress] [LIMITS]
moonlibsync fetch-sync URL --basis OLD (--sig FILE | --sig-url URL) -o OUT [--target-length N] [--merge-gap BYTES] [--max-ranges N] [--verify-sig SIG --verify-key PUB... | --verify-bundle BUNDLE --keyring KEYRING] [--json] [--progress] [LIMITS]
moonlibsync compose-delta DELTA1 DELTA2 [DELTA3...] -o OUT.delta [--json] [--progress] [LIMITS]
moonlibsync x25519-keygen -o SECRET_OUT [--pub-out PUB_OUT] [--json]
moonlibsync keyring-init --trust PUB_HEX_OR_FILE... [--revoke KEY_ID...] --quorum M -o KEYRING.json [--json]
moonlibsync sign-combine SIG1.json [SIG2.json...] -o BUNDLE.json [--json]
moonlibsync verify-quorum PAYLOAD BUNDLE.json --keyring KEYRING.json [--json] [--streaming] [--progress] [LIMITS]
```

以下保留 `0.6.0`–`0.1.0` 各阶段 CLI 手册明细。

---

# MoonLibSync 0.6.0 Native 单文件 CLI 手册

0.6.0 在 100% 保持 0.1.0–0.5.0 全部 20 条子命令、参数语法、Schema 1/2/3 格式、退出码（`0` 成功 / `2` 用法 / `1` 文件/核心/认证错误）及无覆盖原子提交兼容的基础上，新增 **8 条子命令（总计 28 条）** 与多项安全/同步/易用性增强：

1. **Ed25519 发布者数字签名与验签（`YKDshaxing/moonlibsync/crypto`，零新增依赖）**：
   - `moonlibsync keygen OUT_PRIV OUT_PUB`：基于 OS CSPRNG 生成 32 字节 Ed25519 私钥种子与公钥（64 位小写 hex + `\n`，无覆盖原子发布）。
   - `moonlibsync sign IN PRIV_KEY OUT_SIG [--streaming] [--progress] [LIMITS]`：流式计算文件长度与 SHA-256，产出域分离（`"moonlibsync-ed25519-v1\x00"`）Schema 4 `.msig.json` 发布者签名信封。
   - `moonlibsync verify IN SIG_FILE PUB_KEY [--pub-key EXTRA]... [--json] [--streaming] [--progress] [LIMITS]`：纯只读校验（支持多公钥信任列表，RFC 8032 严格点校验与小阶点拒绝），通过退出 `0`，任何篡改或非信任公钥退出 `1` 且 `stdout` 为空。
   - `patch-verified`、`apply-update` 与 `dir-apply --archive` 支持可选 `--verify-sig SIG_FILE --verify-key PUB_KEY...`，在解析/恢复前强制验签（`dir-apply --archive` 同时在解包流中复核 SHA-256 防 TOCTOU）。

2. **AEAD 流式端到端加密封装（`MLSENC01` `.menc`，ChaCha20-Poly1305 + Argon2id）**：
   - `moonlibsync seal IN OUT (--key-file FILE | --passphrase-file FILE) [--chunk-size N] [--argon2-memory N] [--argon2-passes N] [--streaming] [--progress] [LIMITS]`：64 KiB 分块流式加密，每块独立 nonce 并以 56 字节完整文件头 + 块序号 + `is_final` 作为 AAD。
   - `moonlibsync unseal IN OUT (--key-file FILE | --passphrase-file FILE) [--streaming] [--progress] [LIMITS]`：流式解密认证，仅在末块认证通过且无尾随数据时原子提交，任意字节篡改/重排/截断均立即中止并清理临时文件。

3. **双 BLAKE2 Profile、目录移动 0 字节复用与反向回滚**：
   - `signature` 与 `dir-signatures` 新增 `--profile rk-blake2|rollsum-blake2`（支持 `0x72730147` 与 `0x72730137`）；`inspect-signature` 同步识别 `RS_BLAKE2_SIG_MAGIC`。
   - `dir-plan` 与 `dir-pack` 新增 `--detect-moves`（纯重命名/移动/复制采用 `copy-from-basis` **0 字节载荷**，移动后微调支持跨路径 `update-delta-from`），`dir-apply` 自动执行并校验 SHA-256。
   - 新增 `moonlibsync reverse-delta OLD NEW OUT_REV_DELTA [--block-size N|auto] [--sum-size N] [--streaming] [--progress] [LIMITS]`，以及 `dir-apply --save-rollback OUT.mbundle.gz`（在不修改 `BASIS_DIR` 前提下自动产出 `OUT_DIR -> BASIS_DIR` 回滚归档）。

4. **CLI 工程易用性补齐**：
   - `moonlibsync inspect-bundle ARCHIVE [--gzip] [--json] [--progress] [LIMITS] [DIR_LIMITS]`：只读流式校验 `.mbundle` / `.mbundle.gz` 全部头部、载荷长度与 SHA-256。
   - `dir-snapshot` / `dir-pack` / `dir-verify` 新增可重复 `--exclude-from FILE`（读取 `.moonlibsyncignore` 规则文件，跳过空行与 `#` 注释）。
   - `moonlibsync completions (bash|zsh|powershell)`：输出涵盖全部 28 条命令及选项的 Shell 自动补全脚本。

以下保留 0.5.0 及历史各阶段详细契约与测试证据。

---

# MoonLibSync 0.5.0 Native 单文件 CLI 手册

0.5.0 保留 0.4.0 全部 19 条子命令、参数语法、schema 1/2/3 格式、退出码（`0` 成功 / `2` 用法 / `1` 文件与核心错误）及无覆盖原子提交流程 100% 向前兼容，并新增四项关键能力（总计 **20 条子命令**）：

1. **单文件确定性目录归档容器（`--archive` / `--archive --gzip`，`MLSBDL01` `.mbundle` / `.mbundle.gz`）**：
   - `moonlibsync dir-pack BASIS_SNAP SIG_DIR TARGET_DIR OUT_ARCHIVE --archive [--gzip] [--exclude PATTERN]... [--streaming] [--progress] [--min-savings N] [LIMITS] [DIR_LIMITS]`：将 `DirBundleManifest` 与全部 payload 按确定性字典序封装为单一 `.mbundle` 文件（或加 `--gzip` 生成标准 RFC 1952 `.mbundle.gz` 单流文件），通过临时文件 `sync` + `rename(replace=false)` 原子发布。
   - `moonlibsync dir-apply BASIS_DIR BUNDLE_ARCHIVE OUT_DIR --archive [--gzip] [--streaming] [--progress] [LIMITS] [DIR_LIMITS]`：使用纯核心 Sans-IO `BundleArchiveDecoder`（配合有界 `GzipDecoder`）校验并逐文件恢复全新 `OUT_DIR`，绝不覆写已有目录、绝不改动 `BASIS_DIR`；`--gzip` 须与 `--archive` 同用（单独传 `--gzip` 退出码 `2`）。

2. **目录完整性巡检（`dir-verify`）与前置目录剪枝过滤（`--exclude PATTERN`）**：
   - `moonlibsync dir-verify DIR SNAPSHOT [--json] [--exclude PATTERN]... [DIR_LIMITS]`：纯只读扫描目录并与预期 Schema 3 快照逐文件比对长度及 SHA-256；完全一致返回退出码 `0`（`ok: true`），存在任何 `missing` / `extra` / `modified` 项返回退出码 `1` 并输出完整 Schema 3 `moonlibsync-dir-verify` 报告（支持 `--json` 或人类可读摘要）。
   - `dir-snapshot`、`dir-pack` 与 `dir-verify` 支持可重复传入 `--exclude PATTERN`（POSIX glob：`*`、`?`、目录名或相对路径），在进入匹配目录前即剪枝跳过（不会遍历 `.git` / `node_modules` 内部或因其中符号链接失败）。

3. **stderr 节流实时进度条（`--progress`，零 stdout 污染）**：
   - 支持全部 15 条流式/传输子命令（`signature`、`delta`、`patch`、`basis-info`、`make-manifest`、`patch-verified`、`inspect-delta`、`check-patch`、`make-transfer-manifest`、`apply-update`、`compress`、`decompress`、`dir-signatures`、`dir-pack`、`dir-apply`）。
   - 按 `@async.now()` 约 150 ms 节流仅向 `stderr` 输出 `[moonlibsync] <phase> <done>/<total> B (<pct>%) | <rate> MiB/s | ETA <sec>s`，严格保证 `stdout` 零污染（可安全搭配 `--json` 管道）。

```text
moonlibsync dir-pack BASIS_SNAP SIG_DIR TARGET_DIR OUT --archive [--gzip] [--exclude PATTERN]... [--streaming] [--progress] [LIMITS] [DIR_LIMITS]
moonlibsync dir-apply BASIS_DIR IN OUT_DIR --archive [--gzip] [--streaming] [--progress] [LIMITS] [DIR_LIMITS]
moonlibsync dir-verify DIR SNAPSHOT [--json] [--exclude PATTERN]... [DIR_LIMITS]
moonlibsync dir-snapshot DIR OUT [--exclude PATTERN]... [DIR_LIMITS]
```

以下保留 0.4.0 及历史各阶段详细契约与测试证据。

---

# MoonLibSync 0.4.0 Native 单文件 CLI 手册

0.4.0 保留 0.3.x 全部 12 条命令、参数语法、schema 1/schema 2 输出格式、退出码（`0` 成功 / `2` 用法 / `1` 文件与核心错误）及无覆盖原子提交流程 100% 向前兼容，并补齐大文件全链路 `--streaming`、有界 Gzip 压缩封装与完整目录级增量同步闭环（总计 **19 条子命令**）：

1. **全链路 `--streaming` 64 KiB 流式模式（覆盖全部 15 条适用命令）**：
   - 支持：`signature`、`delta`、`patch`、`basis-info`、`make-manifest`、`patch-verified`、`inspect-delta`、`check-patch`、`make-transfer-manifest`、`apply-update`、`compress`、`decompress`、`dir-signatures`、`dir-pack`、`dir-apply`。
   - 不传 `--streaming` 时默认缓冲行为与错误语义 100% 保持不变；传入 `--streaming` 后改用 64 KiB 分块流式读写、`SignatureHasher` / `DeltaScanner` / `PatchDecoder`（含无拷贝 `feed_inspect` 与 `new_format_only`） / `Sha256Hasher` / `GzipEncoder` / `GzipDecoder`，不一次性把整份大文件读入堆内存。
   - **处理 `> 64 MiB` 文件须显式传入 `--max-*`**：默认 `Limits::default()` 仍为 64 MiB / 80 MiB 上限；处理 128 MiB+ 文件时由调用方显式提高 `--max-old-bytes`、`--max-new-bytes`、`--max-delta-bytes`、`--max-output-bytes`、`--max-match-work`（最高 `2147483647`），绝不静默取消资源限制。
   - **流式并发保护与原子提交**：保留叶符号链接拒绝、短读检测、1 字节 EOF 探针、句柄大小复核及独占临时文件；`patch-verified --streaming` 与 `apply-update --streaming` 在全部 SHA-256 校验通过前绝不执行 `rename(replace=false)`，失败自动清除临时文件。
   - 在不支持 `--streaming` 的子命令（`inspect-signature`、`inspect-manifest`、`dir-snapshot`、`dir-plan`）或重复传入 `--streaming` 统一以退出码 `2` 拒绝。

2. **有界单流 Gzip 传输封装（[cmd/moonlibsync/compress_cli.mbt](../cmd/moonlibsync/compress_cli.mbt)）**：
   - `moonlibsync compress IN OUT [--streaming] [LIMITS]`：基于纯零 IO 独立子包 `YKDshaxing/moonlibsync/compress`（封装锁定标准库 `core/compress/gzip`，根核心库保持零实验包），按 `max_new_bytes` / `max_output_bytes` 生成标准 RFC 1952 单流 gzip，可与 `delta` 直接串联。
   - `moonlibsync decompress IN OUT [--streaming] [LIMITS]`：按 `max_delta_bytes` / `max_output_bytes` 解压单流 gzip，内置增量防解压炸弹上限（超出即刻报 `LimitExceeded` 停止展开）、严格拒绝尾随数据（`TrailingData`）、截断（`TruncatedInput`）与头/CRC 损坏（`InvalidDelta`），无覆盖原子提交。

3. **端到端目录级快照、规划与增量分发包（Schema 3，详见 [docs/dir-sync.md](dir-sync.md)）**：
   - `moonlibsync dir-snapshot DIR OUT [DIR_LIMITS]`：按确定性字典序递归扫描目录（拒绝全部符号链接、非普通文件与不安全/大小写碰撞路径），64 KiB 流式计算 SHA-256 后原子输出 Schema 3 快照 JSON。
   - `moonlibsync dir-plan BASIS_SNAP TARGET_SNAP [--json] [DIR_LIMITS]`：纯只读规划两份快照间的 `unchanged` / `add-full` / `update-candidate` / `delete` 动作与 `transfer_upper_bound_bytes`。
   - `moonlibsync dir-signatures DIR SNAPSHOT SIG_DIR [--block-size N|auto] [--sum-size N] [--streaming] [LIMITS] [DIR_LIMITS]`：校验 `DIR` 与 `SNAPSHOT` 一致并事务性生成 `SIG_DIR/sigs/*.sig` 与 `signatures.json`。
   - `moonlibsync dir-pack BASIS_SNAP SIG_DIR TARGET_DIR BUNDLE_DIR [--streaming] [--min-savings N] [LIMITS] [DIR_LIMITS]`：发送端仅凭远端快照与签名目录（绝不访问 `BASIS_DIR`）自动对变更文件做 Delta vs Full 择优，事务性输出自包含增量包 `BUNDLE_DIR`。
   - `moonlibsync dir-apply BASIS_DIR BUNDLE_DIR OUT_DIR [--streaming] [LIMITS] [DIR_LIMITS]`：逐文件核验 SHA-256 并事务性重建全新 `OUT_DIR`，绝不覆写已有目录、绝不改动或删除 `BASIS_DIR`。
   - `[DIR_LIMITS]`（`--max-entries`、`--max-path-bytes`、`--max-depth`、`--max-snapshot-bytes`、`--max-file-bytes`）适用于全部 `dir-*` 命令；`dir-signatures` / `dir-pack` / `dir-apply` 同时接受 `[LIMITS]`。

```text
moonlibsync signature OLD SIG [--streaming] [--block-size N|auto] [--sum-size N] [LIMITS]
moonlibsync delta SIG NEW DELTA [--streaming] [LIMITS]
moonlibsync patch OLD DELTA OUT [--streaming] [LIMITS]
moonlibsync basis-info OLD SIG INFO [--streaming] [LIMITS]
moonlibsync make-manifest INFO SIG NEW DELTA MANIFEST [--streaming] [LIMITS]
moonlibsync make-transfer-manifest INFO SIG NEW DELTA MANIFEST [--min-savings N] [--streaming] [LIMITS]
moonlibsync patch-verified OLD DELTA MANIFEST OUT [--streaming] [LIMITS]
moonlibsync apply-update PAYLOAD MANIFEST OUT [--basis OLD] [--streaming] [LIMITS]
moonlibsync inspect-delta DELTA [--json] [--streaming] [LIMITS]
moonlibsync check-patch OLD DELTA [--json] [--streaming] [LIMITS]
moonlibsync compress IN OUT [--streaming] [LIMITS]
moonlibsync decompress IN OUT [--streaming] [LIMITS]
moonlibsync dir-snapshot DIR OUT [DIR_LIMITS]
moonlibsync dir-plan BASIS_SNAP TARGET_SNAP [--json] [DIR_LIMITS]
moonlibsync dir-signatures DIR SNAPSHOT SIG_DIR [--block-size N|auto] [--sum-size N] [--streaming] [LIMITS] [DIR_LIMITS]
moonlibsync dir-pack BASIS_SNAP SIG_DIR TARGET_DIR BUNDLE_DIR [--streaming] [--min-savings N] [LIMITS] [DIR_LIMITS]
moonlibsync dir-apply BASIS_DIR BUNDLE_DIR OUT_DIR [--streaming] [LIMITS] [DIR_LIMITS]
```

以下保留 0.3.2 及历史各阶段详细契约与测试证据。

---

# MoonLibSync 0.3.2 Native 单文件 CLI 手册

0.3.2 保留既有全部 11 条命令、参数语法、schema 1/schema 2 输出格式、退出码（`0` 成功 / `2` 用法 / `1` 文件与核心错误）及无覆盖原子提交流程 100% 向前兼容，并新增两项实用能力：

1. **新增只读检查子命令 `inspect-manifest MANIFEST [--json] [LIMITS]`**：
   - 自动识别并校验全部四种清单结构（schema 1 `moonlibsync-basis-info` / `librsync-delta`，schema 2 `librsync-delta` / `full-file`），复核严格 UTF-8、无 BOM、禁止重复 JSON 键、容器深度 `<= 2`、总对象字段 `<= 16`、正十进制 `Int64 byte_length`、64 位小写 hex `sha256` 以及适用 `Limits`；
   - **只读与不读载荷**：仅用 64 KiB（`65536` 字节）上限有界读取 `MANIFEST` 本身，拒绝叶符号链接，不读取或认证清单内引用的 `basis`/`signature`/`delta`/`payload`/`result` 实际文件，不在磁盘创建临时或输出文件（可在只读目录执行）；
   - `--json` 输出单行稳定 JSON（顶层 `schema_version: 1`, `command: "inspect-manifest"`, `manifest: { manifest_schema_version, kind, ... }`），其中 `manifest_schema_version` 为整数（`1` 或 `2`），所有 `byte_length` 保持精确十进制字符串。人类可读文本输出末尾声明实际引用文件未被读取或认证。

2. **全命令支持可选 `[LIMITS]` 预算覆盖参数（默认保持 `Limits::default()`）**：
   - 全部 12 条写文件或只读检查子命令在 `--` 之前均支持任意顺序传入下列 9 个 `Limits` 覆盖选项（不允许重复传递同名参数；默认完全沿用 `Limits::default()`）：
     - `--max-old-bytes N`、`--max-new-bytes N`、`--max-signature-bytes N`、`--max-signature-records N`
     - `--max-block-bytes N`（合法值 `1..2147483647`）、`--max-delta-bytes N`、`--max-output-bytes N`
     - `--max-instructions N`、`--max-match-work N`（除 `--max-block-bytes` 外均允许 `0..2147483647`）
   - `--block-size N` 与 `--max-block-bytes M` 之间的上界校验在参数遍历结束后统一检查，因此两项选项前后顺序无关（例如 `signature old sig --block-size 1048577 --max-block-bytes 2097152` 与调换顺序均有效；缺少对应提高时退回 exit code `2`）。
   - 负值、非纯十进制数字、溢出 `2147483647`、`--max-block-bytes 0`、缺值或重复选项统一输出 `usage:` 并以退出码 `2` 结束；`inspect-manifest` 本身的 64 KiB 元数据文本读取上限不受 `--max-*` 放宽，超过 65536 字节仍报 `ReadLimitExceeded`（退出码 `1`）。

```text
moonlibsync inspect-manifest MANIFEST [--json] [LIMITS]
moonlibsync signature OLD SIG [--block-size N|auto] [--sum-size N] [LIMITS]
```

以下保留 0.1.0–0.3.1 各阶段详细契约与测试证据。

---

# MoonLibSync 0.3.1 / 0.3.0 当前契约

0.3.1 保留全部 11 条命令、参数语法、JSON schema、退出码与无覆盖原子提交流程不变，仅更新 `--version` / `--help` 版本号为 `MoonLibSync 0.3.1` 并受益于核心库优化。

自0.3.0提供显式auto、Delta／Full规划和schema2应用；下文历史Commit记录保留当时归属，不能以其“未发布”字样否定本版能力。完整冻结及实际上传状态见[本版发布记录](release-0.3.0.md)。原schema1、标准delta和API、默认2048/32、Limits及工作单位保持兼容；Full不交给rdiff patch，API忽略basis而CLI拒绝--basis。没有新计时、峰值内存或认证承诺。

---

# MoonLibSync 0.2.0：Native单文件CLI

自0.2.0提供三项检查API、PreparedSignature准备/复用、两种清单的制作/解析/编码、verified_patch和对应九条CLI命令。公开类型/错误、默认参数/预算、检查JSON schema1、清单schema1及严格解析/文件提交边界均冻结，详见[本版发布记录](release-0.2.0.md)。当前元数据和CLI版本为0.2.0；上传/注册表验证是否完成以该记录的实际状态为准。

check_patch不认证内容身份；清单制作不证明恢复结果；verified_patch仅实际核验OLD、DELTA和结果，不实际核验缺席的SIG。清单必须可信，无发布者认证。全量缓冲、无稳定总耗时优势和Windows NTFS / Linux ext4 / DrvFS边界不变。

下面按Commit保留的“尚未发布/开发源码/留待后续”均描述当时阶段状态，不是0.2.0能力限制；现行入口与调用语义沿用相应实现章节。

---

# 历史归属：MoonLibSync 0.1.0 Native CLI

0.1.0 提供下述单文件命令与保证边界。Commit16只将版本输出改为 `MoonLibSync 0.1.0` 并同步相应检查；下方Commit13/15的development/not released字样属于当时历史输出，不能作为本版当前输出。模块包交付CLI源码；从注册表下载包构建时明确称为“注册表包源码构建”，不代表预编译二进制安装。发布/消费证据见[发布验收](release.md)。

<a id="commit-18开发源码检查命令"></a>

## Commit 18历史阶段：检查命令

在Commit18阶段，注册表 0.1.0 只有原 `signature`、`delta`、`patch` 文件命令。当时下列命令只属于开发源码，模块元数据与 `--version` 保留0.1.0；自0.2.0已纳入冻结范围，现行版本/发布状态见顶部说明。

```text
moonlibsync inspect-signature SIG [--json]
moonlibsync inspect-delta DELTA [--json]
moonlibsync check-patch OLD DELTA [--json]
```

构建路径与下文一致；Linux ELF 也带 `.exe` 后缀。Windows PowerShell（`$cli` 先设为构建产物路径）：

```powershell
& $cli inspect-signature 'old.sig'
& $cli inspect-signature 'old.sig' --json
& $cli inspect-delta 'update.delta'
& $cli inspect-delta --json 'update.delta'
& $cli check-patch 'old file.bin' --json 'update.delta'
& $cli check-patch 'old file.bin' 'update.delta'
```

Linux Bash 对应为 `"$cli" inspect-signature old.sig --json`、`"$cli" inspect-delta update.delta --json`、`"$cli" check-patch 'old file.bin' update.delta --json`。`--json` 可出现在命令后的路径前、中、后，必须位于 `--` 之前；例如 `inspect-delta --json -- -` 检查字面文件名 `-`，`inspect-signature --json -- --json` 检查字面文件名 `--json`。去掉前一个 `--json` 则以人类文本输出。重复、未知选项、缺少/多余路径、旧命令使用 `--json` 均退出2；旧命令的数值选项仍仅用于 signature。

### 稳定成功 JSON（schema 1）

stdout 为唯一 UTF-8 JSON 对象，以换行结束；没有 BOM、标题、日志、用户路径或原始二进制。顶层 `schema_version` 类型为整数且值为1，`command` 为实际命令字符串。所有计数及字节数（Int64）为十进制字符串，格式化不转浮点、不经过 JS Number。字段和层级如下，不添加“内容正确”标志。

对12字节 `727301470000080000000020` 头部，`inspect-signature --json` 实际输出：

```json
{"schema_version":1,"command":"inspect-signature","summary":{"magic":"0x72730147","profile":"RS_RK_BLAKE2_SIG_MAGIC","block_len":"2048","strong_sum_len":"32","record_count":"0","signature_bytes":"12"}}
```

对8字节 `7273023645000300`（COPY offset=0, length=3），`inspect-delta --json` 实际输出：

```json
{"schema_version":1,"command":"inspect-delta","summary":{"delta_bytes":"8","instruction_count":"1","literal_commands":"0","copy_commands":"1","literal_bytes":"0","copy_bytes":"3","output_bytes":"3"}}
```

以3字节 `abc` 为 OLD，对同一 delta，`check-patch --json` 实际输出：

```json
{"schema_version":1,"command":"check-patch","basis_bytes":"3","summary":{"delta_bytes":"8","instruction_count":"1","literal_commands":"0","copy_commands":"1","literal_bytes":"0","copy_bytes":"3","output_bytes":"3"}}
```

对应人类输出以命令名为首行，逐行打印相同字段；长度字段注明 `bytes`。签名文本说明实际 basis/尾块长度未编码；delta 文本说明尚未校验 COPY 范围；check-patch 文本说明只检查格式与长度范围，没有认证 basis 身份或验证恢复内容。END 不计指令，literal 中零字节照常计入内容。

### 只读、错误与资源边界

私有计划用 `WriteFile(output)` 与 `Inspect(json)` 区分操作。检查分支不调用输出准备、临时文件或提交逻辑，可在普通可读但不可写的目录中执行。SIG/DELTA 沿用同句柄受限读取、EOF探针、大小复核、叶链接拒绝和句柄清理；默认上限分别16777216/83886080字节，没有增加 CLI Limits 选项。完整解析仍受核心记录、块长、指令及预计输出预算限制。

check-patch 先拒绝不支持的 OLD 叶种类，打开只读句柄并查询实际种类和大小；仅对 DELTA 调用 bounded_read，调用公开 check_patch，再在成功输出前复核同一 OLD 句柄大小，所有路径关闭句柄。OLD 默认预算67108864字节，由核心预检检查。OLD 不经内容读取、哈希或恢复缓冲；测试中的注入读取回调只接收 DELTA 路径。大小变化拒绝，同大小修改不能检测；这不是快照、身份认证、恢复内容验证或输出路径可提交证明。

退出0表示该命令定义的检查通过，退出2为用法错误，退出1为文件/预算/核心失败。失败 stdout 为空，stderr 包含命令、相关路径及具体错误类别，例如 InvalidOpcode、TruncatedInput、CopyOutOfBounds、LimitExceeded 或 ReadLimitExceeded。`--json` 不改变失败协议，不输出 JSON 错误对象。只有完整检查和格式化成功后才写 stdout；通道写失败非零退出，已写入部分字节无法普遍撤回。原写文件命令仍成功时 stdout 为空。

私有辅助测试共12项：原6项完整保留，新增6项覆盖参数计划、大于2^53的数值及Int64.MAX的精确格式化、DELTA专用读取、OLD变化复核、句柄关闭及写失败。大数是格式化边界测试，不冒称默认预算可处理该大小文件。CLI 集成以独立 Python JSON 解析器检查唯一对象、重复键、全部字段及类型，涵盖29个原 opcode 向量、全部16种COPY宽度、只读目录、错误后合法调用和真实关闭管道；原集成检查与新增项分别统计于 `_build/cli/report.json`。Windows/NTFS、Linux/ext4及原写入的DrvFS保证边界不变，不由只读检查推导新的提交保证。

# Commit 13：Native 单文件 CLI

基线d7f4f05f3dd3392418eccf089c31748ffe7f21f3。CLI包为cmd/moonlibsync，仅支持Native，通过三项公开字节API计算；核心API、默认Limits、标准格式及JS/Wasm-GC依赖保持不变。probes/signature仍只用于参考互操作，不是产品CLI。

## 构建与真实产物

固定moonc 0.10.20+65efd5b93、moon/moonrun 0.1.20261104及原锁定依赖。安装及选择方法沿用README。Windows选择.toolchain/selected后：

```powershell
moon build cmd/moonlibsync --target native
$cli = "$PWD/_build/native/debug/build/cmd/moonlibsync/moonlibsync.exe"
& $cli --version
& $cli signature "old file.bin" "old.sig" --block-size 2048 --sum-size 32
& $cli delta "old.sig" "new file.bin" "update.delta"
& $cli patch "old file.bin" "update.delta" "restored.bin"
```

Linux选择对应Linux工具链后，正常默认构建路径同样保留.exe后缀：

```bash
moon build cmd/moonlibsync --target native
cli="$PWD/_build/native/debug/build/cmd/moonlibsync/moonlibsync.exe"
"$cli" --version
"$cli" signature 'old file.bin' old.sig --block-size 2048 --sum-size 32
"$cli" delta old.sig 'new file.bin' update.delta
"$cli" patch 'old file.bin' update.delta restored.bin
```

这是Native可执行文件，Linux产物是ELF而不是Windows PE；测试报告记录实际路径和文件魔数，不能自行去掉.exe。上述命令均采用debug默认构建，本笔不提供发行安装器或发布包。本机WSL为保留Windows工具链而使用.toolchain/linux和自定义_build/linux目标，实际运行路径为_build/linux/native/debug/build/cmd/moonlibsync/moonlibsync.exe；CI各平台独立checkout使用默认_build。

## 参数、数据与退出码

```text
moonlibsync signature OLD SIG [--block-size N] [--sum-size N]
moonlibsync delta SIG NEW DELTA
moonlibsync patch OLD DELTA OUT
moonlibsync --help
moonlibsync --version
```

仅signature接受两个选项，可在两个位置参数前、中、后出现，但必须在`--`之前；`--`结束选项识别，此后全部是路径。单独的`-`始终是普通文件名，不表示stdin/stdout。未知/重复选项、缺值、缺路径、多余位置参数和命令均退出2。--help/--version仅作为唯一参数时成功；signature中的--help不是额外缩写。

数字要求完整ASCII十进制数字串，允许正数前导零；拒绝空值、符号、空白、非法后缀、零、负数与溢出。block-size为1..1048576，sum-size为1..32，不截断、钳制或恢复默认。默认2048/32，使用Limits::default，版本输出为0.1.0 development/not released，并由烟雾测试核对moon.mod，不表示正式发布。

| 退出码 | 含义与输出 |
| --- | --- |
| 0 | 文件操作成功时终端无二进制或额外日志；help/version只输出stdout文本 |
| 2 | 命令/参数错误，stderr提供用法问题 |
| 1 | 文件、大小限制、核心计算或提交/清理错误；stderr含操作、相关路径及错误类别/OS信息 |

核心计算仍使用SyncError，CLI将其明确类别写入诊断；文件错误留在私有CLI错误层，不增加核心变体，不依赖未处理异常栈。

## 输入范围与有界读取

| 子命令 | 第一输入 | 第二输入 |
| --- | --- | --- |
| signature | OLD≤67108864字节 | 无 |
| delta | SIG≤16777216字节 | NEW≤67108864字节 |
| patch | OLD≤67108864字节 | DELTA≤83886080字节 |

路径先按平台Path.resolve规范化并解析实际输出父目录；任何已存在的输出条目都拒绝，包括文件、目录、硬链接、符号链接和悬空链接。输入输出的同路径、相对/绝对、点段、Windows大小写/分隔符等价写法由规范化及OS条目查询保护，不只比较原始字符串。父目录必须已存在，CLI不创建目录。Windows缺失输出的叶名还拒绝冒号及尾部点/空格，避免备用数据流等不明确名称。

输入叶节点仅接受普通文件，叶符号链接（包括悬空链接）、目录、管道、设备等拒绝；两个只读输入可恰好是同一文件。父目录中的正常链接可经realpath解析，但输入和父目录应由调用者信任并在操作期间保持稳定。不承诺对恶意替换路径的防护或事务一致快照。

每次读取先查询路径种类，再打开ReadOnly/OpenExisting；随后在同一句柄上检查实际种类和初始大小N。已知N超过对应上限即拒绝，尚未分配N字节读取缓冲。通过后仅分配N，循环read_at，每次最多65536字节，按实际返回数推进；提前EOF、短读耗尽或读取错误失败。末尾只再读取一个字节作EOF探针，并复核句柄大小。逻辑传输至多N+1字节，存储至多N字节加1字节探针；任何增长（即使仍未到默认上限）或大小变化都拒绝，不扩展缓冲去追随增长。句柄由defer在所有正常返回/异常路径关闭。

同大小的并发内容修改未必能被识别，大小检查不是快照。应用必须保持输入稳定；delta只读取SIG和NEW，不推断或查找OLD，烟雾测试会在delta期间移走OLD。本实现补足读入阶段限制，仍是全量Bytes缓冲，不是常量内存流式算法。

## 无覆盖发布、清理及保证边界

顺序为参数/路径检查→有界读取→核心计算→输出同目录独占创建临时文件→完整write→文件sync(only_data=false)→close→rename(replace=false)。临时名由OS随机16字节生成，格式.moonlibsync-<hex>.tmp，CreateNew且POSIX permission0600；Windows权限继承父目录，core忽略POSIX permission。最终路径从不调用默认覆盖write_binary，也不先删除目标。

固定core runtime/fs.c已实际核对：Linux调用renameat2(RENAME_NOREPLACE)；Windows调用SetFileInformationByHandle(FileRenameInfoEx)，replace=false时Flags=0，旧系统回退MoveFileExW也不设置MOVEFILE_REPLACE_EXISTING。同目录避免跨文件系统移动；不支持所需操作的OS/文件系统返回错误，CLI清理自己临时文件，不回退覆盖。

| 性质 | 本笔支持的范围 |
| --- | --- |
| 已有目标保护 | 在已验证后端，即使另一个进程在预检后抢先创建目标，提交也不替换该目标；三组并发竞争均只有一个成功、完整结果 |
| 正常失败 | 计算失败尚未创建临时文件；写入/同步/提交失败关闭并只清理本次成功CreateNew的路径；不会删除最终目标 |
| 临时名碰撞 | CreateNew失败不授予清理所有权，不删除其他操作/用户已有的同名临时文件 |
| 清理失败 | 返回1，保留原始错误和cleanup failed路径/原因，不报告成功；残留路径由调用者按诊断处理 |
| 提交可见性 | 依赖被验证文件系统的单次同目录无覆盖重命名；完整数据在提交前已写完并关闭；竞争测试不等于所有FS/并发读者行为均已证明 |
| 崩溃与持久化 | 文件sync完成后才提交，但未同步父目录，也无启动恢复日志；不承诺断电恢复、崩溃后无临时残留或跨多个输入事务一致性 |

本机Windows Native/NTFS和Linux Native/ext4正向流程已验证。WSL的/mnt/d DrvFS本机实测对该renameat2标志返回EINVAL：CLI退出1、输入不变、无最终输出且临时清理成功。DrvFS不在该Linux正向保证内；这与Windows Native/NTFS是不同后端。网络盘、其他文件系统、所有旧版Windows及恶意父目录替换未全面验证，不能从一次竞态测试泛化。

## 测试与报告

```powershell
./scripts/cli-smoke.ps1
```

```bash
bash scripts/cli-smoke.sh
```

两个包装脚本共用Python驱动，PowerShell显式检查LASTEXITCODE，Shell使用set -euo pipefail并exec。驱动只构建一次真实产品二进制，运行6项Native私有辅助测试；再直接调用该二进制验证正常三命令、空文件、二进制字节、空格路径、完整/短尾、默认/显式/边界参数、--/字面-、错误、稀疏max+1输入、路径别名、链接、真实权限失败及三组竞争。权限失败先由同一执行身份验证真实不可写，结束恢复原权限并实际重新写入探针；不对普通可写目录伪造失败。只调整本次测试目录，不改全局设置。

6项私有测试使用不暴露给用户的函数回调，控制读取后的增长/截短、部分写失败、提交前目标抢占、临时名撞名和清理失败；没有产品故障注入参数或环境变量。所有失败后再完成一次完整signature/delta/patch；检查输入、已有输出及旁观临时文件不变，正常成功清理测试目录。复用门槛new8200、COPY≥8192且delta<new，本机实际delta18/COPY8197。

本机Windows NTFS执行79项集成场景和6项辅助测试；账号缺少创建符号链接权限，4项链接检查明确未执行、不计通过，未修改权限开关。Linux ext4执行81项和6项，含全部链接检查。支持符号链接的Windows runner还会执行这4项，总83；实际同SHA数量及可选能力以CI报告为准，不预先把未执行写成通过。

报告默认_build/cli/report.json、commands.log、native-helper-tests.log，记录实际二进制路径/魔数、文件系统、工具链、SHA/dirty、每场景退出码、未执行项、权限证明及清理结果；自定义MOONLIBSYNC_BUILD_DIR时在该目录/cli。MOONLIBSYNC_CLI_TMP_PARENT只控制测试驱动的临时根，不是产品选项。WSL共享Windows工作区时已实测：

```bash
MOON_HOME="$PWD/.toolchain/linux" \
PATH="$PWD/.toolchain/linux/bin:/usr/bin:/bin" \
MOONLIBSYNC_BUILD_DIR=_build/linux MOONLIBSYNC_CLI_TMP_PARENT=/tmp \
bash scripts/cli-smoke.sh
```

这让Linux正向文件操作位于ext4而报告仍在工作区；不会把DrvFS提交降级。原99库测试按根包选择在Native/JS/Wasm-GC各执行一次，CLI6仅Native另计；原6 Python工具、274对/496参数/3968恢复、82/29消费和所有参考/失败门禁均保留。报告分别作为现有任务产物，不新建三目标重复矩阵。止于Commit13，Commit14示例/整体验收、基准、源码包及发布不在本笔完成范围。

## Commit 14：Linux Native 文件交换

选择固定Linux工具链，先运行 `bash scripts/rebuild-reference.sh`，然后实际执行：

```bash
python3 scripts/file_exchange.py
```

WSL工程在/mnt/d时设置 `MOONLIBSYNC_CLI_TMP_PARENT=/tmp`，使用ext4临时目录；不在DrvFS放正向输出。CI checkout所在Linux文件系统支持无覆盖提交。脚本核对固定moonc、rdiff2.3.4及上游完整SHA，构建正式cmd/moonlibsync，核对ELF魔数，在独立临时目录创建512字节old与515字节new后实际运行：

```text
rdiff -H blake2 -R rabinkarp -b 64 -S 32 signature old.bin upstream.sig
<product-cli> delta upstream.sig new.bin moon.delta
rdiff patch old.bin moon.delta upstream-restored.bin
<product-cli> signature old.bin moon.sig --block-size 64 --sum-size 32
rdiff delta moon.sig new.bin upstream.delta
<product-cli> patch old.bin upstream.delta moon-restored.bin
```

两份restored均与独立new逐字节相等；签名完整字节一致，实际moon.delta严格检查内容与COPY>=512。真实命令/绝对CLI路径、退出码、版本、文件系统和源码SHA/dirty保存于 `_build/exchange/commands.log` 与 `report.json`，实际交换文件保存于其独占files-*目录。临时目录只清理本次拥有的内容，不覆盖已有输出。这是两条Linux Native演示，单列于274对/496参数/3968恢复之外；不代表JS/Wasm-GC直接调用rdiff或发布包消费者验证。

## Commit 15：release基准与CLI冻结

用户默认debug构建及其真实路径保持前文不变。基准显式运行 `moon --target-dir RUN/build build cmd/moonlibsync --target native --release`，真实ELF路径为 `RUN/build/native/release/build/cmd/moonlibsync/moonlibsync.exe`，Linux仍保留.exe；脚本检查当前--help、实际路径、魔数和哈希，不回退到debug。Linux正向基准把两端可执行文件、输入和新输出均放在ext4临时目录，原始命令和构建身份见[基准](benchmarks.md)。

计时包含本CLI的完整受限读取、计算、文件sync和无覆盖提交，与rdiff的文件保证不同。本笔没有关闭安全路径、改变预算或增加CLI参数来获取更好数字。冻结本页语法、退出码、输入稳定责任、链接及现存输出保护、失败清理和NTFS/ext4/DrvFS边界；最终源码包、安装器、Mooncakes发布及注册表消费未执行。

## Commit 22：清单文件命令（仅开发源码）

```text
moonlibsync basis-info OLD SIG INFO
moonlibsync make-manifest INFO SIG NEW DELTA MANIFEST
moonlibsync patch-verified OLD DELTA MANIFEST OUT
```

完整两端可运行流程、长度/SHA拒绝字段与读取上限见[清单说明](manifests.md#commit-22受校验应用与文件流程)。三项均仅一个最终输出，成功stdout/stderr为空；退出码沿用0/1/2。拒绝--json、重复/多余/未知参数；`--`和普通文件名`-`保持现有含义。错误诊断含操作及输入/输出路径。make-manifest不需要或查找OLD；patch-verified没有SIG输入，不声称实际验证SIG文件。必须可信地获取MANIFEST；不提供发布者认证。

所有读取沿用bounded_read。验证前可只读检查输出路径，结果长度/摘要未通过绝不创建临时或最终文件。通过后复用原同步和无覆盖发布器，既有输入/输出别名、目录、符号链接、竞争、仅清理自有临时文件和NTFS/ext4/DrvFS边界均不变。新增3项Native辅助测试覆盖同步失败清理和后续成功、验证失败不调用发布器、参数路径解析；总15项（前述12项保留）。CLI新增文件流程独立统计为manifest_cases_passed，原original/inspection计数不混入新功能。

## Commit 23：阶段 A 组合验证（开发源码）

候选验证从实际分发ZIP解包内容构建产品CLI，记录真实构建路径及可执行SHA-256；不复用仓库二进制。新增候选流程运行三项JSON检查与basis-info→delta→make-manifest→patch-verified；发送端实际移除OLD，12类拒绝检查输入/已有输出未变，失败无临时或最终输出，最后再次正常提交。原314/315项CLI及各15辅助测试独立保留。入口和候选目录配置见[阶段A说明](../tests/stage-a/README.md)。

候选消费使用明确本地workspace替换，不是注册表消费。复用未观察到稳定总耗时优势，仍为全量缓冲；本笔不重新计时、不改写0.1.0历史发布证据。Commit24的版本决定、冻结、最终包/许可证审计、发布SHA/CI绑定、Mooncakes新版本发布及无替换注册表消费仍待后续，不创建标签或Release。

## Commit 25 开发源码：显式 auto

当前Git构建的 `signature OLD SIG --block-size auto [--sum-size N]` 支持小写auto；0.2.0注册表原包没有该选项。默认仍2048/32，数字不变，零不是auto。sum-size auto、大小写变体、空值、负数及重复数字/auto均为用法错误。选项位置、`--`和字面`-`规则不变。

有界OLD读取及输入变化校验后，以实际Bytes长度调用推荐API；成功stdout仍为空，通过 `inspect-signature SIG --json` 查看实际数字块长，schema不变。沿用全部文件保护、临时清理、退出码以及NTFS/ext4/DrvFS边界；Linux产物仍是带.exe后缀的ELF。规则、数据量和可运行API示例见[自动块长](auto-block.md)。

## Commit 26 开发源码：单输出传输流程

`make-transfer-manifest INFO SIG NEW DELTA MANIFEST [--min-savings N]`读取并验证已有候选，只写schema2清单，不重新生成delta或复制NEW。按清单kind传DELTA或NEW。`apply-update PAYLOAD MANIFEST OUT [--basis OLD]`先解析清单，再按kind有界读取；Delta要求basis，Full明确拒绝basis且不读OLD。全部校验成功才进入原临时文件、sync、关闭、无覆盖提交流程；0/2/1退出码、空stdout、stderr诊断、选项位置/分隔符/字面-及文件系统边界不变。完整[语义与示例](updates.md)。原0.2.0注册表包没有这两条命令。
