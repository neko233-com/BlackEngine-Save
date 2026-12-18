# Save233 参考

`blackengine-save233` 1.0.0 · 单入口 `src/Save233.wang` · 纯 Wang，无外部依赖。

文本存档，能 diff、能进 git、能人眼排查。同一份数据必得同一串字节 —— 这点对"存档损坏复现"和"云存档冲突检测"是硬需求。

---

## 1. 文件格式

```
WANGSV1
v=3
m=第三章 · 面试
i:gold=1200
i:hp=-4
s:name=小林
s:node=shop
ck=a4742555
```

| 行 | 含义 |
| --- | --- |
| `WANGSV1` | 魔法头，必须第一行 |
| `v=<int>` | 存档版本号，迁移的唯一依据 |
| `m=<text>` | 自由元信息（章节名、时间戳字符串都行），可省略 |
| `i:键=整数` | 整数项 |
| `s:键=文本` | 字符串项 |
| `ck=<8 hex>` | 前所有行（不含本行）的 Adler-32 |

规则：

- 键在**整数表与字符串表共用同一个命名空间**：写 `i:k` 会干掉同名 `s:k`，反之亦然。读的时候不用猜类型。
- 键按字节序排序输出，所以插入顺序不影响字节；`Map` 的插入序被完全忽略。
- 空行跳过；行尾 `\r` 兼容 CRLF。
- 校验只覆盖 `v=` 到最后一个数据项，`ck` 行自身不参与。

## 2. 转义

只转义会破坏行格式的字符：

| 原字符 | 编码 |
| --- | --- |
| `\` | `\\` |
| 换行 | `\n` |
| 回车 | `\r` |

其他字符（含空格、`=`、中文、emoji）原样保留。解码遇到非法转义（如 `\q`、结尾孤立 `\`）直接报错，不猜。

## 3. 校验

**Adler-32**，不是 CRC32 —— 原因很实在：Wang 没有位运算（`&`、`|`、`^`、`~`、`<<`、`>>` 全部不存在），CRC32 得用 32 轮移位模拟，慢到不值得。Adler-32 只用加法与取模，跨后端逐位一致，查单字符篡改、截断、错位完全够用。

语义分工要清楚：

- `doc.ok == true` → 结构可解析
- `doc.checksumOk == true` → 内容与校验一致

**两者都要看。** 篡改过的存档通常仍能解析，只是 `checksumOk` 为 false，是否拒收由你决定（线上建议拒收并提示"存档损坏"）。

## 4. API

```wang
let s = sv.SaveNew(3);
sv.SaveSetInt(s, "gold", 1200);
sv.SaveSetStr(s, "name", "小林");
s.meta = "第三章";

let text = sv.SaveEncode(s);        // 落盘交给 fs.write_text
let doc  = sv.SaveDecode(text);     // doc.save 是可用的 Save
```

| 分组 | 函数 |
| --- | --- |
| 构造 | `SaveNew(version)` |
| 整数 | `SaveSetInt` / `SaveGetInt`（缺省 0）/ `SaveHasInt` / `SaveDelInt` |
| 字符串 | `SaveSetStr` / `SaveGetStr`（缺省 `""`）/ `SaveHasStr` / `SaveDelStr` |
| 统计 | `SaveCount` / `SaveIntKeys` / `SaveStrKeys`（均按字节序） |
| 编解码 | `SaveEncode` / `SaveDecode` / `Checksum` / `Hex8` / `ParseHex8` |
| 转义 | `Escape` / `Unescape`（返回 `ok` + `text`）/ `StrLess` / `ParseI64` |

## 5. 版本迁移

迁移是**数据驱动**的：不改代码，只声明"哪一版该做什么"。

```wang
let plan = sv.PlanNew();
sv.PlanRename(plan, 1, "hpMax", "maxHp");   // v1 -> v2：改名
sv.PlanDrop(plan, 2, "legacyFlag");         // v2 -> v3：删废弃键
sv.PlanDefaultInt(plan, 3, "currency", 7);  // v3 -> v4：补默认值
sv.PlanDefaultStr(plan, 4, "playerName", "无名");

let res = sv.PlanApply(plan, doc.save);
```

- 每步必须**严格 +1 版本**，`PlanApply` 只走 `from == 当前版本` 的步骤，缺环就停在原地（`ok = true` 但 `applied` 少于预期），绝不跳版本猜数据。
- `rename` 会自动处理 int/str 两种类型。
- `defint` / `defstr` **只在键不存在时**补值，不会覆盖玩家数据。
- 未知 `op` 直接返回 `ok = false` 与错误原因；迁移循环超过 4096 步也报错。

## 6. 多槽位

```wang
let st = sv.StoreNew();
sv.StorePut(st, "slot1", s);
sv.StoreSlots(st);          // 按字节序：autosave, slot1, slot2 …
sv.StoreEncodeAll(st);      // WANGST1 整包，每槽自带 ck
```

`Store` 只是内存里按槽名索引的 `Save` 表；落盘、加密、上传都交给调用方。`StoreEncodeAll` 的价值是能一次产出**可比对的整包字节**，云存档冲突检测直接比字符串。

## 7. 测试与限制

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Save233.wang
& $wang test tests -j 1          # 13 passed
& $wang run examples\Demo.wang
```

明确不做：

- 不做文件 IO：路径、原子写、备份轮转是 `fs` 和平台层的事。
- 不做加密/签名：Adler-32 只防意外损坏，**不防蓄意篡改**。要防作弊就叠加 HMAC 或服务端校验。
- 不做二进制格式：文本体积换可读性，几千项以内无所谓；真要省体积，把 `SaveEncode` 的结果过一遍 gzip/brotli。
- 不做浮点：整数 + 定点（存 ×1000 的 int）足够，浮点在跨后端上有精度坑。
- 不解析 `StoreEncodeAll`：整包目前只保证能产出、能比对；需要读回就按 `[槽名]` 分段自己切，或者直接存单槽文本。