# MoonLibSync 0.7.3 / 0.7.0：增量扩展、密码学与 HTTP Range 资源契约

0.7.0–0.7.3 保持 `0.1.0`–`0.4.0` 全部 `Limits::default()` 与 `DirLimits::default()` 默认预算、`0..2147483647` 检验范围及 `MatchWork` v2 计量语义不变（`0.7.2`–`0.7.3` 在 `1.0.0-rc1` 下以显式迭代深度遍历维持 `manifest_depth` / `signature_json_depth` / Keyring 深度边界，并保证 `dir-apply --save-rollback` 反向交换 `max_old_bytes`/`max_new_bytes`），针对 0.5.0–0.7.3 新特性确立以下显式资源上限：

1. **HTTP `Range` 拉取与区间规划（`RangeFetchOptions`，[range_sync.mbt](../range_sync.mbt)）**：
   - 默认值：`merge_gap_bytes: 4096L`（4 KiB）、`max_ranges: 256L`。
   - `apply_range_fetch` 强制核对 `plan.ops.length() <= limits.max_instructions`、`plan.ranges.length() <= min(65536, limits.max_instructions)`、`1 <= plan.block_len <= limits.max_block_bytes`、区间严格递增互不相交及总目标长度受 `limits.max_new_bytes` / `limits.max_output_bytes` 约束。
   - Native CLI `fetch-sync` 在安排区间 GET 前按 `min(limits.max_new_bytes, limits.max_output_bytes)` 封顶远程长度，单次 HTTP `HEAD`/`GET` 均施加 `60 s`（`60000 ms`）I/O 超时、至多 `5` 跳安全 `3xx` 重定向，并在还原后强制重算 `.sig` 摘要（连同可选签名/仲裁验签）通过后才原子重命名提交。
2. **多代 Delta 合并（`compose_deltas` / `compose_delta_chain`，[compose_delta.mbt](../compose_delta.mbt)）**：
   - 按 `Limits` 限定每步输入/指令/输出长度；只读合并时仅保留指令索引并二分查找，不需要还原中间版本的整文件载荷缓冲。
3. **密码学 `SealLimits` 与 Keyring 上限（`crypto/`）**：
   - `SealLimits::default()`（[crypto/aead.mbt](../crypto/aead.mbt)）：`max_input_bytes = 64 MiB`（`67108864`）、`max_output_bytes = 80 MiB`（`83886080`）、`max_chunk_size = 1 MiB`（`1048576`；合法分块 `1024..=1048576`）、`max_argon2_memory_kib = 65536`（上限 `262144`）、`max_argon2_passes = 8`（上限 `16`）、`max_argon2_lanes = 4`。
   - `MLSENC02` 多接收方信封至多 **64** 个接收方槽位；`TrustKeyring` 与 `SignatureBundle`（[crypto/keyring.mbt](../crypto/keyring.mbt)）固定 JSON 上限（`64 KiB` / `128 KiB`）、至多 **64** 个受信任公钥、至多 **256** 个吊销 key ID 与至多 **64** 条签名记录。
4. **有界 Zlib / Raw DEFLATE（[compress/zlib.mbt](../compress/zlib.mbt)）**：
   - 继承单成员有界输出契约，任何超出 `max_output` 立即停机报 `LimitExceeded`，存在尾随字节报 `TrailingData`。
5. **CLI 并行与浏览器安全cap**：
   - 目录并行 `--jobs N` 限制于 `1..=64`（使用 `@async.all` 分批但始终按字典序汇总结算结果）；Web Studio Live CORS HTTP `Range` 施加 `64 MiB`（`67108864` B）目标字节安全上限。
   - 上述上限均为**逻辑边界与资源预算契约，不构成操作系统级进程峰值 RSS 或 OOM 恢复保证**。

以下保留 `0.4.0`–`0.1.0` 历史资源与内存模型文档。

---

# MoonLibSync 0.4.0：流式大文件、Sans-IO 解码、目录预算与资源契约

0.4.0 在完全保持 0.3.2 全部 `Limits` 默认值（`OLD/NEW` 64 MiB、`SIG` 16 MiB、`DELTA` 80 MiB、`records/instructions` `1,000,000`、`block` `1 MiB`、`match_work` `256M`）、`0..2147483647` 合法校验范围及 `MatchWork` v2 计量不变的前提下，完成以下 0.4.0 扩展：

1. **Sans-IO `PatchDecoder` 与流式 `Sha256Hasher`**：
   - `PatchDecoder`（[stream_patch.mbt](../stream_patch.mbt)）将 `COPY` 区间拉取权（`PatchStep::CopyBasis(UInt64, Int32)`，每次 `1..65536` 字节）与零拷贝 `EmitLiteral(BytesView)` 交还调用方驱动，统一支撑同步 `Bytes` / `BasisReader`、Native 异步 `async/fs` 与浏览器分块场景；所有 `UInt64` 基线边界检查与 `output`/`instruction` 预算均在发出 `CopyBasis` 第一步之前完成；任意解析/预算/尾随错误通过 `errdefer { self.failed = true }` 永久失效；`PatchApplier` 内部复用 `PatchDecoder`，保持 0.3.2 接口 100% 不变。
   - `Sha256Hasher`（[sha256.mbt](../sha256.mbt)）封装 `@sha2.Hasher::new(kind=Sha256)` 为 O(1) 常数内存流式摘要状态，按 `0 <= max_bytes <= 2147483647L` 在每次 `update` 前做溢出与上限预检，错误即失效；允许受校验流式补丁在写入临时文件的同一趟遍历中完成整文件 SHA-256 计算。
2. **CLI `--streaming` 模式（64 KiB 分块管线）**：
   - 支持 `signature`、`delta`、`patch`、`patch-verified`、`apply-update`；与用户显式传入的 `--max-*` 配合可处理超过默认 64 MiB 上限的大文件，同时保持 O(1)（`signature`/`patch`/`patch-verified`/`apply-update`）或 O(`block_len`) + 64 KiB（`delta` 对单块滑动窗和 literal 缓冲，`SIG` 索引本身仍为 `O(records)`）有界内存。
   - 并发/原子安全：`patch-verified --streaming` / `apply-update --streaming` 先流式验证 `OLD` SHA-256（拒绝失败时不建临时文件），再一边校验 `DELTA` SHA-256 并向独占临时文件写出恢复字节、一边累计恢复输出 SHA-256；仅当所有长度/SHA-256、EOF 探针与 `OLD` 句柄大小复核全部通过后才执行 `sync` 与无覆盖 `rename(replace=false)`（否则删除临时文件、绝不提交）。
3. **目录快照与规划独立预算（`DirLimits`，[dir-sync.md](dir-sync.md)）**：
   - 与单文件清单（64 KiB / 16 字段 / 深度 2）严格隔离，提供 `DirLimits`（默认 `max_entries=4096`、`max_path_bytes=1024`、`max_depth=32`、`max_snapshot_bytes=1 MiB`、`max_file_bytes=64 MiB`），约束 Schema 3 `dir-snapshot` 与 `dir-plan`。

以下保留 0.3.2 / 0.3.1 / 0.3.0 与早期历史资源契约文档。

---

# MoonLibSync 0.3.2：核心资源契约与流式契约

0.3.2 保持全部九项 `Limits` 默认值（`OLD/NEW` 64 MiB、`SIG` 16 MiB、`DELTA` 80 MiB、`records/instructions` `1,000,000`、`block` `1 MiB`、`match_work` `256M`）与合法区间（`0..2147483647`，`max_block_bytes` `1..2147483647`）及校验优先级完全不变。以下补充 0.3.2 的三项核心更新：

1. **`MatchWork` v2 计量模型与 `SignatureIndex` 存储**：
   - `SignatureIndex` 在既有 `sorted_weaks` / `sorted_indices` 基础上增加 `bucket_weak : FixedArray[UInt32]` 与 `bucket_start : FixedArray[Int32]`（`M = next_pow2(max(2, 2 * u))`，装载因子 `<= 0.50`，`O(n)` 线性空间，永不按 `2^32` 分配）。
   - `MatchWork` v2 将 `build_signature_index`（预收 `2 * M` + 每次插入探测 `1`）、开放定址查询探测（每探测 `1`）、以及 Pending Literal Run 延迟刷出纳入同一共享工作账本；所有收费均在对应分配或计算动作之前完成，失败不退款且不更改已有签名/`PreparedSignature` 状态。精确公式与边界值见 [matching.md](matching.md)。
2. **零 IO 分块流式状态机契约（兼容 `native` / `js` / `wasm-gc`）**：
   - **`SignatureHasher`**（[stream_signature.mbt](../stream_signature.mbt)）：仅保存单块滚动弱校验状态（`UInt32`）与单个 `@blake2.Hasher` 状态（O(1) 常量哈希工作区）及待取出的签名字节；每次 `update` 在修改状态前先用 `signature_plan` 校验累计总长，配合 `take_ready` 逐块排出记录可保持缓冲输出为 O(1)，`finish` 输出未补零尾块并产生与 `signature()` 逐字节一致的结果。
   - **`DeltaScanner`**（[stream_delta.mbt](../stream_delta.mbt)）：复用只读共享 `PreparedSignature`；内部仅持有 O(`block_len`) 滑动窗口缓冲（压缩阈值随 `step = max(block_len, 4096)` 有界回收）以及至多 **64 KiB（`65536` 字节）** 的 Pending Literal 暂存缓冲（达到 64 KiB 即封装为标准 `Literal` 指令写往 `ready` 并支持 `take_ready` 排出），同时对跨块连续匹配的 `COPY` 自动合并；`finish` 完成 EOF 短尾逐字节 rollout 匹配与 `END` 编码；任意错误通过 `errdefer { self.failed = true }` 永久失效（fail-closed），不影响调用方持有只读的 `PreparedSignature`。
   - **`PatchApplier` + `BasisReader`**（[stream_patch.mbt](../stream_patch.mbt)）：逐字节流式解析 `0x72730236` delta，不缓冲整份 delta 或恢复输出；对 `Literal` 负载即收即通过回调切片写出；对每个 `COPY` 先在 `UInt64` 域验证 `offset <= basis_len && length <= basis_len - offset` 与 `Limits`，再以不超过 **64 KiB（`65536` 字节）** 的分块从 `BasisReader::read_at` 拉取并回调输出，严格校验 `END`（`TruncatedInput` / `TrailingData`），并在错误发生时通过 `errdefer` 置为不可复用失效态。**安全提醒**：向磁盘写恢复输出时，流式调用方仍须写入隔离临时文件，并在 `PatchApplier::finish()` 及外部完整性校验（如 SHA-256）全部通过后再执行原子提交。
3. **CLI 预算覆盖选项（可选 `[LIMITS]`）**：
   - `cmd/moonlibsync` 允许在命令行显式传入 9 项 `--max-*` 整数参数以缩小或有界放大运行预算；未显式传入时完全保持 `Limits::default()` 不变，且 `inspect-manifest` 始终额外受 64 KiB 元数据文本读入上限约束。详见 [cli.md](cli.md)。

以下保留 0.1.0–0.3.1 历史资源与内存模型文档。

---

# MoonLibSync 0.3.1 / 0.3.0 当前契约

0.3.1 保持全部九项 `Limits` 默认值、校验顺序与 `MatchWork` 计量单位完全不变；`inspect_signature` 现改为 O(1) 头/对齐/预算校验（不再分配每条记录的 `SignatureRecord` 与摘要副本），`PreparedSignature::summary` 为 O(1) 只读标量返回，`PreparedSignature::plan_update` 复用 `PreparedSignature::delta` 的预算重检与独立 `MatchWork`。

自0.3.0提供显式auto、Delta／Full规划和schema2应用；下文历史Commit记录保留当时归属，不能以其“未发布”字样否定本版能力。完整冻结及实际上传状态见[本版发布记录](release-0.3.0.md)。原schema1、标准delta和API、默认2048/32、Limits及工作单位保持兼容；Full不交给rdiff patch，API忽略basis而CLI拒绝--basis。没有新计时、峰值内存或认证承诺。

---

# MoonLibSync 0.2.0：资源契约

自0.2.0提供三项检查API、PreparedSignature准备/复用、两种清单的制作/解析/编码、verified_patch和对应九条CLI命令。公开类型/错误、默认参数/预算、检查JSON schema1、清单schema1及严格解析/文件提交边界均冻结，详见[本版发布记录](release-0.2.0.md)。当前元数据和CLI版本为0.2.0；上传/注册表验证是否完成以该记录的实际状态为准。

check_patch不认证内容身份；清单制作不证明恢复结果；verified_patch仅实际核验OLD、DELTA和结果，不实际核验缺席的SIG。清单必须可信，无发布者认证。全量缓冲、无稳定总耗时优势和Windows NTFS / Linux ext4 / DrvFS边界不变。

下面按Commit保留的“尚未发布/开发源码/留待后续”均描述当时阶段状态，不是0.2.0能力限制；现行入口与调用语义沿用相应实现章节。

---

# 0.1.0 资源契约

## Commit 21 清单解析与摘要工作

清单入口沿用并先验证全部Limits；不新增配置字段或改默认值。解析先限制JSON输入65536字节，再严格UTF-8（不忽略BOM）、core完整解析（容器深度2、重复键拒绝），树构造后检查最多16个总对象字段。该后置字段检查不宣称预阻止每次JSON分配，前阶段由输入/深度限制约束；数组不满足schema。byte_length先在Int64域逐位受检，再对应basis/old、signature、delta、result/output预算；SIG至少12、DELTA至少5。实际NEW还受max_new_bytes约束，声明result不误用max_new_bytes。

实际文件SHA-256每次先检查输入长度，显式Sha256并确认32字节输出；不会收费原匹配工作预算。接收端还可能保留完整重生成SIG，解析记录、摘要工作区、JSON树/文本和编码转换副本可与输入共存，全量缓冲不等于常量内存或RSS上限。发送端以check_patch做声明basis长度预检，不分配虚拟OLD或恢复输出。公开可构造类型在每个编码/消费入口重验，不作为认证凭证。

新增20项库测试（含9组独立SHA边界向量和3组清单对照），在原137项上增至每目标157项；旧19项资源测试继续保留，工具/CLI/互操作/封装探针分别统计。详见[清单文档](manifests.md)。没有改变历史基准及其未显示稳定总耗时优势的结论；不为本笔换SHA重跑性能基准。

## Commit 20 开发源码每次复用的独立预算

PreparedSignature::delta 依次验证全部Limits、原始签名字节数、块长、记录数、new字节、输出字节、最小5字节delta，之后创建独立MatchWork，空目标直接编码、非空复用原扫描器。宽松prepare不能绕过严格调用限制；max_old_bytes不用于推测basis长度，只要求配置合法。原profile/表示范围已验证，无需读原始签名。每次工作预算覆盖全部窗口建立/重建、rotate/rollout、候选与摘要、指令合并及容量搬移，不重复收取已完成的索引建设，不在辅助函数中重置预算。

调用期间，对象的记录/摘要/最终序号数组与调用者输入、新窗口/匹配摘要、指令视图/存储、结果及转换副本可同时存活。结果和new不存回对象；失败丢弃局部状态，无退款或全量literal退路。多对象驻留存储相加，不声称常量内存、线程安全或文件身份认证。旧一次性预算和所有默认值不变。

新增10项复用测试（公开6项、白盒4项），保留原127项，各目标137项；外部编译探针12次和新示例运行另计。固定参考新增32次恢复，以及实际基准756份输出恢复独立统计；原274对/496用例/3968恢复、CLI214/215及各12私有辅助、Python6和发布工具4均保留。普通CI仅执行复用工具自检与32次参考恢复，不跑完整计时或性能阈值。[基准说明](benchmarks-prepared.md)公开每轮总成本与结构规模，未测RSS/堆峰值。

## Commit 19 开发源码准备预算与存储

prepare_signature 首先验证全部九个 Limits 字段，再完整解析签名，最后用独立 MatchWork 建索引。适用四项为签名字节、记录数、块长、匹配工作；不读取 basis，不受合法但不适用的 old/new/delta/output/instruction 零上限限制。字节预算先于短头部，profile/参数/对齐/表示检查顺序不变，索引费用不足不改写成签名损坏。原默认值与一次性 delta 共享工作计量均不变。

准备峰值可同时存在：调用者输入、解析记录数组及各条拥有的强摘要副本、两个索引序号数组。索引3n初始化费用在两次数组分配前预收，归并比较/写入逐动作收费；解析可能在工作预算不足前已有有界分配。成功对象仅保留原始输入字节数、包含元数据/记录的Signature、一个最终排序数组。原始签名字节、第二个排序临时数组、另一份完整摘要副本及MatchWork均不保留。错误不返回半成品；每次准备独立，无全局缓存、basis、句柄或后续可扣减的共享余额。

每个同时存活的对象分别承担记录/摘要/排序存储，调用者持有的输入也可能继续存活；这些是逻辑容量约束，不是进程RSS峰值或常量内存保证。封装只读不等同已验证线程安全。原字节数、magic、块长、摘要长、记录数及UInt64偏移可供Commit20重新校验更严格限制，但复用方法尚未提供。

新增12项（公开5项、白盒7项），在原115项上增至每目标127项。check.py 从两个准备测试文件提取真实名称，在原无过滤三目标执行中核对80+19+16+12，不另开矩阵或混入CLI/工具测试。CLI仍为Windows214、Linux215项集成及每端12项私有辅助，Python互操作工具6项和发布工具4项另计。既有历史章节计数保持原阶段归属。

## Commit 18 开发源码 CLI 资源边界

检查命令沿用默认 Limits，SIG/DELTA 沿用原 bounded_read（先查普通文件、同句柄大小、有界读取、EOF探针、大小复核和关闭），没有无上限 read_all。check-patch 的 OLD 使用 open_regular_input 后只查询句柄种类/大小；DELTA 读取回调不能接收 OLD 路径，之后由核心检查 basis 预算与 COPY 范围，成功时再复核 OLD 大小。该路径不创建 basis Bytes、恢复缓冲或临时结果文件；解析的有界元数据仍可能分配。同大小内容变化、快照及文件身份不在保证范围。

核心三目标仍各115项测试。Native CLI私有辅助测试从6项增至12项，原6项与新增6项分列；CLI集成的原场景/检查新增场景各自统计，不混入库资源台账。新CLI进入现有两平台步骤，不增加矩阵或修改预算。

## Commit 17 开发源码检查入口

以下新增入口尚未进入注册表 0.1.0；九个 Limits 字段及默认值完全不变，所有入口仍先验证全部配置字段。

| 入口 | 适用限制 | 检查时的存活结构 |
| --- | --- | --- |
| inspect_signature | max_signature_bytes、max_block_bytes、max_signature_records | 已存在的输入、精确容量记录数组、每条强摘要副本；不计算哈希 |
| inspect_delta | max_delta_bytes、max_instructions、max_output_bytes | 已存在的输入、指令数组、借用 literal 视图；不读取 basis |
| check_patch | max_old_bytes 加上 inspect_delta 的限制 | 同一完整解析数组，复用 patch_size 范围/输出预检，再生成整数摘要 |

`check_patch` 在完整解析前先检查负 basis 长度及 basis 预算；先完成解析才检查 COPY 范围。三入口均不生成恢复缓冲，不需要 basis 内容，不收费匹配工作；不适用的限制字段仍须配置合法。Int64 统计受既有共同集合上限约束，字节累积在 UInt64 域先检查上限再加，COPY offset 在范围证明前不窄化。返回类型只有标量和嵌套标量摘要，不保留输入或解析结构。

“不恢复输出”不表示零分配、常量内存或 RSS 上限：签名记录和摘要副本可与输入共存，delta 指令存储随受限指令数增长；调用者的输入早已分配。检查调用路径直接为 parse_signature / parse_delta、patch_size、summarize_delta，没有调用 patch 或创建虚拟 basis。白盒测试检验共用帮助函数，无大分配或墙钟速度断言。

新增16项真实测试（13项公开黑盒、3项白盒），原80项和19项资源测试保留，各目标总数115。`check.py` 从这两个新增测试文件取得名称与数量，在同次无过滤根包执行中核对总数；资源19项继续单列，CLI/互操作/Python工具不并入库计数。下文99项计数均保留原阶段归属。

本版沿用下列Commit12/15已验证的默认值、逻辑收费与内存边界，Commit16没有提高预算或改变执行路径。发布包的存在与资源保证分别核对；基准包括启动、I/O和同步，不是CPU/堆峰值证明。以下保留资源契约及其历史修复归属。

# Commit 12：资源契约与全量缓冲内存模型

基线 ebca75e597be8a43c88e957f97a22de217beee2c。三项公开 API、SignatureOptions、默认2048/32、标准格式、严格END、稳定候选选择及依赖均不变。全部入口先Limits.validate；随后只使用该操作适用字段。下表的大小指逻辑字节或项目数量，不是总堆或总CPU上限。

## 九个字段与适用范围

所有字段是Int64配置值，合法范围0..2147483647，只有max_block_bytes必须1..2147483647。配置非法返回InvalidOptions(字段名)，包括在该操作中不适用的字段。默认值未提高。

| 字段 | 默认值 | 单位 | signature | delta | patch |
| --- | --- | --- | --- | --- | --- |
| max_old_bytes | 67108864 | 字节 | basis输入 | 不读取basis | basis输入 |
| max_new_bytes | 67108864 | 字节 | 不适用 | new输入 | 不适用 |
| max_signature_bytes | 16777216 | 字节 | 签名输出 | 签名输入 | 不适用 |
| max_signature_records | 1000000 | 条 | 生成记录 | 解析及索引记录 | 不适用 |
| max_block_bytes | 1048576 | 字节 | 生成块长 | 签名块长 | 不适用 |
| max_delta_bytes | 83886080 | 字节 | 不适用 | 编码输出，含magic/END | delta输入，含magic/END |
| max_output_bytes | 67108864 | 字节 | 不适用 | 预计恢复长度，即new长度 | 恢复输出 |
| max_instructions | 1000000 | 条 | 不适用 | 最终保留的合并后数据指令 | 解析的literal/COPY，不含END |
| max_match_work | 268435456 | 逻辑工作单位 | 不适用 | 索引、匹配、扫描、指令及其容量增长 | 不适用 |

项目预算不足为LimitExceeded；必要整数表示、受检乘加或索引失败为IntegerOutOfRange。格式和范围错误保持InvalidSignature、UnsupportedSignatureProfile、InvalidDelta、InvalidOpcode、TruncatedInput、TrailingData、CopyOutOfBounds各自分类，不合并成资源错误。

## 实际检查时机与限制对象

以下记basis长度O、块长B、记录数n、强摘要长度s、编码字节Z。

| 阶段 | 分配/工作之前的检查 | 规模约束 |
| --- | --- | --- |
| signature_plan | 配置、选项及表示范围、basis、块、记录数、输出乘加/索引、签名字节预算 | count=ceil(O/B)，Z=12+count*(4+s)；计算不先窄化或溢出 |
| signature输出与摘要 | 完整plan通过才signature_header和逐块hash | 输出固定Z字节，真实尾块不补零；不消耗匹配工作 |
| parse_signature | 输入预算、完整头/profile、字段、记录对齐、块表示/预算、记录预算、最大名义偏移 | 通过后精确分配n个记录槽，再逐条复制s字节摘要；不按UInt32值域分配 |
| build_signature_index | 3*n工作单位在两次n槽分配前预收 | 两个Int32排序数组；只排序号，不复制第二份摘要；比较/写入继续逐动作收费 |
| delta入口 | 配置、完整签名解析，再new长度和预计恢复长度、至少5字节编码预算 | 签名解析可能已产生受限记录存储，才发现new预算不足 |
| delta扫描/累积 | 查询/摘要/滚动更新先收费；替换或追加前检查合并后的编码大小和逻辑指令数 | literal为原new视图；增量size始终含magic与END；不在末尾才拒绝海量指令 |
| 指令容量增长 | 原追加动作收费后，先检查字节/指令，再预收新容量槽数+搬移的活跃槽数 | 首槽容量1，之后倍增但不超过max_instructions；reserve完成才push，替换不扩容 |
| encode_delta | 配置、指令数、每条非零长度、预计输出及编码乘加、delta字节、输出索引 | 所有输出分配前预检完成；保留原最短编码，不受新增计量替代 |
| patch入口及解析 | 配置、basis预算，再parse_delta完整通过END/尾随 | 命令存储由输入字节、指令数及预计输出约束；此前合法前缀可能已分配元数据 |
| patch_size与执行 | 全部COPY在UInt64域检查offset≤basis_len、length≤basis_len−offset，减法形式累计输出，再索引转换 | 通过后才分配恢复缓冲；只读原basis，失败不返回半成品 |

“预检”针对对应阶段，不表示任何失败前都不分配。索引初始分配收费通过后，后续排序可再因工作不足失败；完整delta解析可先保存受限命令，再因尾部损坏失败。所有这类局部状态不向调用者暴露，也不污染下次独立调用。

内部wire只接受1/2/4/8大端宽度，先检查完整跨度与值域再读写，失败写入不留半个参数；它不自行读取Limits。read/write、checked_index、checked_block_offset、checked_match_end由调用者组合。内部parse_delta限制delta输入、数据指令和预计输出；encode_delta限制输出delta及同口径指令/预计输出，不接收basis。内部parse_signature/encode_signature执行签名字节、记录、块预算；它们不替代公开入口的basis/new预算，也不认证真实basis身份。

## 工作审计及实际修复

Commit7/10既有单位保持：索引初始化3*n；归并每比较/写入1；二分探测1；弱组存在检查1；每窗口强摘要1+真实窗口字节数（不是截断摘要长度）；每候选1；完整比较预收s；窗口建立/重建1+实际字节数；调度1；rotate3；rollout2；追加/合并有界元数据动作1。未命中也收费，无弱候选不哈希，同一窗口候选再多也只计算一次强摘要。一次公开delta仅一个MatchWork，所有阶段共享；失败收费不扣该次不足的动作，已扣不退，辅助函数不重置，超限不回退literal。

实际缺口是原追加动作中Array.push可能触发O(k)搬移，但只计1单位。先加入失败回归，旧代码在预算3（追加1+新槽2+搬移1实际需4）时意外成功，80旧项通过且新回归失败。修复为显式保留容量：容量不足时先收new_capacity+live_length，再reserve_capacity和push；扩容时活跃前缀长度等于旧容量，内部搬移逐槽已计量。新容量用Int64倍增并截断到已验证指令上限，转换受检。该计量按槽访问抽象，不是分配器耗时或CPU周期。记录解析另在已知count预检后精确预留，避免动态倍增多余槽；65条记录现在容量65，而不是自动扩为128。

原单abc/3/16精确工作32→33；三候选末条命中82→83；空索引abc纯literal16→17，均因为首个新槽新增1单位。这是新增动作的推导，不是提高预算绕过失败；默认值、既有查询/摘要单位和格式错误顺序未改。后续扩容费用依真实活跃槽数及新容量计，不被固定1掩盖。替换/连续COPY合并不追加容量费用，低指令上限仍允许真正连续块合并。

计量之外的签名解析受字节/记录/块约束，最终编码及复制受指令和字节约束，signature与patch不强行引入匹配预算。常数次元数据动作、运行时引用处理及回收不是全库CPU契约。本审计不将max_match_work称为总分配量、总CPU或精确时间限制。

## 集中测试与错误优先级

resources_wbtest.mbt新增19项，与原80项合计99项。以下16项适用关系均用need−1拒绝、need通过、need+1通过验证；测试向量小，精确需求独立由wire长度或既有单位推导。

| 入口/向量 | 字段及need |
| --- | --- |
| signature，abc，block2/strong16 | old3、block2、records2、signature_bytes52（12+2*(4+16)） |
| delta，abc签名block3/strong16，new=abc | signature_bytes32、records1、block3、new3、output3、delta_bytes8、instructions1、match_work33 |
| patch，literal X + COPY(0,3)，basis abc | old3、delta_bytes10、output4、instructions2 |

空签名12字节、空delta5字节另作少1/等于/多1；零记录允许空区，零输出/零指令允许空恢复，END不计数。空new仍解析签名，但跳过索引/扫描，工作0可以通过。不适用的合法0字段不误限其他操作；九字段负值及大于Int32上界在三入口均拒绝。max_block_bytes=0本身非法，返回InvalidOptions而非LimitExceeded。

公开检查顺序保持：

- signature：全部配置→block选项→strong选项→必要表示→old预算→block预算→记录预算→输出表示→签名字节预算；例如巨大block先返回IntegerOutOfRange，不能因同时old不足统一写成LimitExceeded。
- delta：全部配置→完整签名解析的原顺序→new预算→output预算→delta至少5→共享预算及扫描。签名输入预算先于头部截断；记录对齐先于block窄化，所以高位block配截断记录仍是TruncatedInput，完整头才是IntegerOutOfRange。
- patch：全部配置→basis预算→完整delta解析→COPY与输出预检→分配。完整parse优先于早期坏COPY，因此尾随数据/截断/保留opcode可以先返回；大length先被预计输出预算拦截，高offset且小length再返回CopyOutOfBounds，零length仍InvalidDelta。

19项还覆盖128个同弱键/31字节相同前缀且末尾不同的攻击元数据、全部不匹配/末候选成功、64次重复窗口与不可合并COPY、512字节连续miss、窗口实际输入长度（包括256字节窗口、仅1字节摘要前缀仍预收257哈希单位）、无力支付rollout、扩容前余额/容量/长度/size不变、容量上限、UInt64/乘加/索引/写入极值及三操作交错失败复用。人工签名通过真实格式解析，不冒称真实不同内容的弱校验碰撞。精确例：128条索引1728，完整查询4237且只哈希一次；最后比较少1时保留31不够支付32，不发生退款。64重复窗口总2942含190扩容单位；512无匹配总2562含rotate和EOF。拒绝位置由余额及实际控制流证明，不以墙钟快慢或OOM判断。

旧80项保留，其中涉及新增费用的精确边界更新推导；原6项Python工具检查保留。scripts/check.py仍每目标执行一次无过滤全套测试，复用同次stdout统计19资源项及总99，不另外跑资源矩阵。_build/resources/report.json和三目标日志记录实际退出码、观察总数、源码SHA/dirty和三点契约数；与_build/interop报告分别统计，CI在现有Windows/Ubuntu任务保存资源产物。

## 全量缓冲内存模型（结构推导，未测量峰值）

记O=basis字节，N=new字节，S=签名输入字节，n=记录数，s=摘要长度，K=最终指令数，D=delta输入字节，Z=编码输出字节，R=恢复字节。下列是主要活跃结构关系，不是实测堆峰值：

| 路径 | 可能同时持有的主要结构 |
| --- | --- |
| signature | 调用者O；输出固定缓冲Z；转换中的结果Bytes最多再Z；每块RabinKarp及BLAKE2b状态/128字节块缓冲、压缩临时数组及32字节摘要/前缀 |
| delta解析/索引 | 调用者S与N；n个记录对象和n*s摘要副本；索引排序期间两个n槽Int32数组，返回索引复用记录/摘要 |
| delta扫描/编码 | 上述记录/索引；C槽命令数组和K个枚举/视图元数据；编码缓冲Z及转换结果至多再Z；扩容期间旧C与新容量短暂并存；单窗口摘要状态 |
| patch | 调用者O及D；解析命令数组与literal借用视图；通过全部预检后的R缓冲，转换中最多再R结果Bytes |

signature输出大小Z=12+n*(4+s)。解析记录槽精确n，摘要副本合计n*s；无第二份完整候选摘要。生成命令容量C不超过max_instructions，几何保留使其为O(K)，扩容期间新旧都可能存活；解析delta使用标准Array增长，K>0时容量规模不超过max(8,2*K)，逻辑指令限制不是该运行时容量本身。记录对象、枚举、视图、数组头、对齐及引用的实际字节另计。排序及生成保留关系是线性规模，不按2^32开表。

literal视图不复制payload，却可能保活整个new或delta输入。最终Bytes::from_array在固定core的JS/Wasm-GC路径会复制；Native在独占且覆盖完整底层数组时可能复用，不能据此保证所有目标只有一个输出副本。BytesView::to_owned整段可共享原Bytes，子区间通常分配；解析签名的strong区间是子区间，确实产生每记录副本。固定mooncrypt按128字节块处理消息，当前可达摘要状态大小有界，但每次压缩有临时对象，未回收垃圾及收集器时机另计，不推断全进程常量内存。

输入Bytes在调用前已经由调用者获取；输入上限无法阻止此前的分配。单字段上限不限制全部同时存活结构、容器容量、运行时/依赖开销、其他线程或进程内对象。全量缓冲API不承诺常量内存流式处理。普通不可信输入错误用SyncError返回，不承诺操作系统内存耗尽也能转换成普通错误并恢复。本轮没有执行OOM或峰值堆测量，未把这些结构推导写成实测数字。

## 必需回归范围与停止边界

完整保留274独立输入、496参数用例、3968恢复、八组合各496的互操作计划和固定指纹；随机/穷举/短摘要不删减，不给无限预算。原82次签名消费、29次delta验证、参考重建、两类损坏副本拒绝、工具缺失/比较失败门禁及门禁后正常恢复继续执行。默认预算下的实际同SHA结果见交付报告及CI产物。止于Commit12，正式CLI、流式API、最终跨目标交付、打包发布及0.1.0验收不在本笔完成范围。

## Commit 13 文件适配补充

核心资源默认值及上述99项库测试不变。CLI只在Native包引入文件系统，用公开API计算；读入前检查普通文件和同一打开句柄初始大小N，已知超限不分配N，实际分块读取至N并额外用1字节EOF探针检查增长，再复核大小，所有正常/异常路径关闭。增长或截短拒绝，不追随新增内容；同大小并发修改不提供快照保证。CLI的OLD/NEW/SIG/DELTA分别对应原输入上限，不新增核心IO错误或配置。

CLI读取缓冲和最终Bytes可能短暂共存，两个输入、核心中间结构及结果也可能共存；有界读入不是常量内存算法或进程总内存限制。输出同目录CreateNew临时文件及无覆盖重命名保证边界见cli.md，文件sync不等于父目录持久化。本机DrvFS不支持该Linux提交操作时明确失败，不通过降低安全性来让测试通过。

scripts/check.py现显式选择根库包完整99项，避免把Native CLI专属6项加进JS/Wasm-GC资源报告。CLI真实二进制烟雾另报平台场景数，6项Python互操作工具另计，原完整互操作规模不变。

## Commit 15 冻结与测量口径

本次冻结上述九字段原默认值、适用阶段、错误与共享收费，不提高预算或改用新资源模型。实际基准仅观测同一Linux Native文件流程耗时及字节/COPY/指令数量，原始轮次与方法见[基准](benchmarks.md)。没有测量运行时堆峰值、RSS峰值或CPU周期，不能用这些时间或文件大小替代本页的全量缓冲/中间结构推导。失败或未校验样本禁止进入成功统计；没有通过超限后丢弃样本改善数字。首版冻结不改变资源失败后的独立调用复用契约。

## Commit 22：受校验补丁

verified_patch先检查全部配置与声明预算、实际basis/delta预算、长度和两次输入SHA，再解析一次delta并预检指令数、COPY和累计输出；result长度在唯一共享复制器分配恢复缓冲之前核对。实际长度和输出SHA核验后返回。signature描述符使用max_signature_bytes但无实际SIG；result使用max_output_bytes，不以max_new_bytes误限接收端。SHA费用不消耗max_match_work，合法0仍允许恢复，所有无关配置仍须合法。

输入Bytes、命令数组和literal视图、恢复FixedArray、Bytes转换副本与SHA依赖内部存储可同时存活；最后核验失败时这些内部存储已可能分配，只是不返回/提交。CLI还持有受限文件读取缓冲与转换副本、64KiB清单及JSON树。这里没有峰值RSS测量、流式或常量内存保证。新增文件命令保留同句柄大小/EOF检查、同步与无覆盖提交，不降低保证来绕过DrvFS。

## Commit 23：阶段 A 资源契约汇总

| 层次 | 检查阶段与逻辑预算 | 活跃/保留存储及限制 |
|---|---|---|
| inspect_signature | 全部Limits→完整签名解析→摘要；signature字节、记录数、block预算 | 解析记录与强摘要副本在调用期间存在；返回只保留整数统计 |
| inspect_delta / check_patch | 完整delta解析→统计；check_patch再以实际basis长度检查全部COPY | 命令元数据与literal视图存在至调用结束；不读取OLD内容，不证明身份 |
| prepare_signature | 输入签名与当前限制校验；准备的索引/排序工作使用本次预算 | 对象长期持有解析记录、摘要Bytes与序号索引，不持有basis、文件句柄、扫描窗口或全局预算 |
| PreparedSignature::delta | 每次重检当前签名/记录/block预算；独立MatchWork计扫描、候选比较和命令增长 | 对象已付的准备预算不再收费；当前更严限制不能绕过，失败不修改对象或后续扫描预算 |
| 清单解析 | 输入≤65536字节→严格UTF8/无BOM→JSON容器深度2和重复键拒绝→构造树后总字段≤16→schema/描述符 | 字段数是建树后检查；树先受字节与深度限制，不称为逐字段分配前计费；长度字符串受检到Int64后应用对应预算 |
| SHA-256 | 实际输入大小预检后哈希，明确Kind::Sha256并要求32字节摘要 | 哈希费用不属于匹配工作单位；不提供总CPU上限或认证 |
| verified_patch | 配置/四描述符→实际输入预算/长度→basis和delta哈希→单次完整解析/COPY预检→预计result长度→共享复制→实际结果长度/哈希 | 结果长度预检先于恢复缓冲分配；输入、解析数组/视图、恢复FixedArray、Bytes转换及哈希内部存储可共存；摘要失败后内部缓冲已经可能存在，但不返回 |
| 正式CLI | 同句柄普通文件有界读取、大小与EOF复核；INFO/MANIFEST≤65536，其余沿用对应Limits | 验证前不创建临时文件；成功后CreateNew、完整写入、sync、close、无覆盖提交。NTFS/ext4已验证，DrvFS不支持提交时失败，不降级 |

这些是逻辑字节、项目数和既有工作单位，不是进程RSS峰值、总CPU、常量内存或事务快照保证。并发同大小修改、恶意路径替换、断电与目录持久化边界不变。本笔未提高默认预算、未更改锁文件/协议，也未发现需要修改运行库执行代码的缺陷。

## Commit 25 推荐器资源契约（开发源码）

`recommend_block_len`只算元数据，仍先校验全部九项Limits。负长度、非法摘要长度分别为InvalidOptions(basis_len/strong_sum_len)，超old/签名字节/记录或无合法块长为LimitExceeded。先查12字节头部预算；空输入允许0条记录。非空允许记录数取记录与字节预算的较小值，先检查正数再除，ceil用商与余数，2次幂在Int64中至多31次翻倍，最终复用signature_plan。

合法零max_match_work及其他不适用零预算不消耗或阻止纯推荐，非法配置仍拒绝。不分配与basis长度或候选块数成比例的结构，不增加逻辑匹配工作计量。成功保证同长度输入的签名资源预检可行，不承诺全流程峰值内存或最佳delta。原全量缓冲、索引/转换副本和默认预算未变。更小块可增加签名与索引规模，见[完整规则与有限对照](auto-block.md)；该开发能力未发布到原0.2.0。

## Commit 26：规划及两种负载预算（开发源码）

plan_update先验全部Limits和非负阈值，再完整调用原delta；所有签名/输出/工作错误原样可见，没有超限转Full。候选delta、NEW及索引/指令/转换副本在选择前可能共存，不免除生成成本或保证峰值下降。apply_update全部Limits优先；Delta复用verified_patch的old/delta/output预算与分配前预检，Full用new/output上限并检查描述符一致性、实际长度和摘要，不用max_delta_bytes也不读basis。合法但不适用零预算与非法配置区分；错误顺序、内存结构详见[更新规划](updates.md)。默认Limits、逻辑工作单位、一次性/Prepared记账和policy v1均未变，未测RSS，不发布新能力。
