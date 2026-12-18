# AGENTS

- 库名 `blackengine-save` 1.0.0，单入口 `src/Save.wang`；不拆多文件（Wang 不跨文件导出类型）。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- 最新 Wang 规范：实例操作写成**类方法**（`s.SetInt(...)`、`s.Encode()`、`plan.Apply(s)`、`store.EncodeAll()`）；顶层保留编解码与工具函数（`SaveNew` / `SaveDecode` / `StoreDecodeAll` / `PlanNew` / `StoreNew`）。
- **Wang 没有位运算**：`& | ^ ~ << >>` 全部不存在。校验值只能用加法/取模构造（Adler-32 就是为此选的），别写 CRC32。
- **字符 vs 字节**：`Len()` / `Substr` 是字符下标；`AsBytes()` 才是字节。混用会 `not a char boundary` 崩溃。
- `val`、`let`、`fn` 是保留字，不可作标识符/字段名。
- `Map.Keys()` 返回定长数组 `[string]`，要当 List 用必须手工转（见 `SortedKeys`）。
- 字符串里裸 `{` 会被当插值；含花括号的内容用 `r##"..."##`。
- 规则：无文件 IO、无墙钟、无随机、无全局可变状态。落盘/加密/上传都是调用方的事。
- 改动后必跑：`wang check src\Save.wang`、`wang test tests -j 1`（必须 15/15）、`wang run examples\Demo.wang`。
- 格式改动的硬约束：**输出字节必须确定性**（键排序 + 固定行序），否则存档无法比对、diff 全是噪声。加字段只能追加可省略的行，并同步提升 `v=`。
- 多槽位整包的 `ck=` 是 `Checksum(slot + "\n" + body)` 信封校验；解析时必须回读校验并核对 `n=` 与槽数一致。
- 迁移必须严格逐级（from == 当前版本才执行），不允许跳版本猜数据、不允许默认值覆盖玩家数据。