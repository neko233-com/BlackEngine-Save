# Save 参考

`blackengine-save` 1.0.0 · 单入口 `src/Save.wang` · 纯 Wang，无外部依赖 · 最新 Wang 规范（类方法 + List 新方法 + `@Test`）。

## 快速上手

```wang
import "../BlackEngine-Save/src/Save.wang" as sv;

let s = sv.SaveNew(3);
s.SetMeta("第三章 · 面试");
s.SetInt("gold", 1200);
s.SetStr("name", "小林");
let text = s.Encode();

let doc = sv.SaveDecode(text);
if (!doc.ok) { /* 结构坏了，doc.error 说明原因 */ }
if (!doc.checksumOk) { /* 结构合法但被改过 */ }
```

## 文件格式

```
WANGSV1
v=3
m=第三章 · 面试
i:gold=1200
i:hp=50
s:name=小林
ck=a4742555
```

- 头固定 `WANGSV1`（`Header()`）；`v=` 必填恰好一次；`m=` 可选恰好一次；`i:` / `s:` 行按 key 字节序排序；空行忽略。
- `ck=` 是 `Checksum(body)` 的 8 位小写 hex，`body` 为 `v=` 行（含可选 `m=` 与所有 `i:`/`s:` 行）以 `\n` 连接（不含尾 `\n`）。
- 解码接受 CRLF；`ck` 之后出现任何数据行报错。`ok` 与 `checksumOk` 分开，调用方应同时检查。
- `v` / `m` 重复、未知行类型、坏数字、重复 key（int 与 str 共用命名空间）、坏转义、坏 hex 均报错并带行号。

## `Save`

| 方法 | 说明 |
| --- | --- |
| `SetInt(k,v)` / `GetInt(k)` / `HasInt(k)` / `DelInt(k)` | 整数（缺省 `0`）；写入时自动清同名 str；`Del*` 返回是否删掉 |
| `SetStr(k,v)` / `GetStr(k)` / `HasStr(k)` / `DelStr(k)` | 字符串（缺省 `""`）；写入时自动清同名 int |
| `Has(k)` / `Count()` | 任意类型查询 / 总条目数 |
| `IntKeys()` / `StrKeys()` | 字节序键列表 |
| `SetMeta(v)` / `Meta()` / `Version()` | 元数据与版本 |
| `Encode()` | 输出完整存档文本（头 + body + `ck`） |

`SaveNew(version)` 构造。

## 解码结果 `Doc`

`ok` / `error` / `save` / `checksumOk` / `storedChecksum` / `actualChecksum` / `entryCount`。

`SaveDecode(text) -> Doc`。结构错误时 `ok = false`；结构合法时 `checksumOk` 告诉你校验是否通过。

## 工具函数 / 类型

- `StrLess(a,b)` 字节序比较；`Escape(v)` / `Unescape(v) -> Unesc { ok, text }`。
- `Checksum(s)`（Adler-32，空串为 `1`）；`Hex8(v)` / `ParseHex8(s) -> Hexed { ok, v }`。
- `ParseI64(s) -> Num { ok, v }`：可选负号 + 十进制数字。
- `Header()` = `"WANGSV1"`，`StoreHeader()` = `"WANGST1"`，`Version()` = `"1.0.0"`。

## 版本迁移

`PlanNew()` 返回迁移计划；每步必须严格 `to == from + 1`，否则 `AddStep` 返回 false 并写 `Plan.Error()`。

| 方法 | 说明 |
| --- | --- |
| `Rename(from, oldKey, newKey)` | int 或 str 改名（同名目标若已存在会被覆盖） |
| `Drop(from, key)` | 删 int 或 str |
| `DefaultInt(from, key, v)` | 缺失时补 `v`；已有（任意类型）不覆盖 |
| `DefaultStr(from, key, v)` | 缺失时补字符串；已有不覆盖 |
| `StepCount()` / `Error()` | 步数 / 计划错误 |
| `Apply(save) -> MigResult` | 从存档当前版本逐级推进到无可用步骤为止；成功 `ok=true` 并给 `fromVersion / toVersion / applied` |

- `Apply` 从当前版本找 `from == version` 的步骤；无步骤可做即正常结束（不要求存档恰好在最新版）。
- 未知 op（手工塞进 `steps` 的）报 `unknown migration op <op>`；`applied > 4096` 防环报 `migration loop`。

## 多槽位 `Store`

| 方法 | 说明 |
| --- | --- |
| `Put(slot, save)` | 空槽名返回 false |
| `Has(slot)` / `Get(slot)` / `Delete(slot)` | 查询（未知 `Get` 返回空 `Save`）/ 删除 |
| `Count()` / `Slots()` | 槽数 / 字节序槽名列表 |
| `EncodeAll()` | 整包输出 `WANGST1` + `n=<槽数>` + 每槽 `[slot]` + body + `ck` + `end` |
| `StoreDecodeAll(text) -> StoreDoc` | 解析整包：结构校验、信封校验、槽数核对、重复槽拒绝；返回 `StoreDoc { ok, error, store, slotCount }` |

- 整包信封 `ck = Checksum(slot + "\n" + body)`（槽名未转义原文）；槽名在 `[ ]` 内做 Save 转义以支持任意字符。
- 任一段失败整包拒绝，不返回半包。

## 边界

不做文件 IO、加密签名、二进制格式、浮点。Adler-32 防意外损坏，不防蓄意篡改。
## 深度补充

- `Save.Equal(other) -> bool`：比较版本、元数据与全部 int/str 键值（与插入顺序无关）。
- `Save.Clone() -> Save`：深拷贝，之后两个 `Save` 互不影响。
- `Store.Merge(other, preferOther) -> int64`：合并槽表并返回冲突槽数；`preferOther=true` 时冲突以 `other` 为准（放入的是克隆），否则保留自己；新槽直接拷入。
- `StoreDecodeAll` 在 `end` 之后只允许空行，出现其他内容报 `data after end at line N`。
