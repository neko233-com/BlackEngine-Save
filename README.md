# BlackEngine-Save233

给 BlackEngine / Wang 游戏用的**文本存档库**：能 diff、能进 git、同内容必得同字节。带校验、版本迁移链、多槽位。

```
WANGSV1
v=3
m=第三章 · 面试
i:gold=1200
s:name=小林
ck=a4742555
```

```wang
import "Save233.wang" as sv;

let s = sv.SaveNew(3);
sv.SaveSetInt(s, "gold", 1200);
sv.SaveSetStr(s, "name", "小林");
let text = sv.SaveEncode(s);          // 交给 fs.write_text

let doc = sv.SaveDecode(text);
if (!doc.ok) { return 1; }            // 结构坏了
if (!doc.checksumOk) { /* 拒收或提示损坏 */ }
```

## 装

```powershell
git clone https://github.com/neko233-com/BlackEngine-Save233.git
```

```wang
import "../BlackEngine-Save233/src/Save233.wang" as sv;
```

## 能力

| 能力 | 说明 |
| --- | --- |
| 文本格式 | `i:`/`s:` 行 + 魔法头 + `ck`，键按字节序，插入顺序不影响字节 |
| 单一命名空间 | int 与 str 共用键空间，`SaveSetStr` 自动清掉同名 int，读的时候不用猜类型 |
| 校验 | Adler-32（Wang 无位运算，CRC32 不划算）；`ok` 与 `checksumOk` 分开看 |
| 转义 | 只转 `\`、`\n`、`\r`；非法转义直接报错不猜 |
| 版本迁移 | 数据驱动四操作：`PlanRename` / `PlanDrop` / `PlanDefaultInt` / `PlanDefaultStr`，严格逐级 |
| 多槽位 | `Store` 内存槽表 + `WANGSST1` 整包编码，便于整包比对与云存档冲突检测 |
| 严格报错 | 坏头、未知行、重复键、校验后还有数据、坏 hex —— 全部带行号 |

完整 API 与语义见 [`docs/Save233.md`](docs/Save233.md)。

## 边界

不做文件 IO、加密签名、二进制格式、浮点。Adler-32 防意外损坏，**不防蓄意篡改** —— 防作弊请叠加 HMAC 或服务端校验。

## 测试

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Save233.wang
& $wang test tests -j 1              # 13 passed
& $wang run examples\Demo.wang
```

## 版本

1.0.0 — 首版：编码/解码/校验/转义/迁移/槽位。

## License

MIT