# 最终身份计划 v1：Shell 证书编码规范

官网：[finalidentityplan.org](https://finalidentityplan.org)

证书输入由 core 规范定义：

https://github.com/finalidentityplan/v1-core-spec

本文只定义证书字节的两种传输编码：

1. Crockford Base32 文本；
2. Data Matrix 分片。

## 1. 输入

输入是一条完整的证书字节串：

```
Certificate = FIP01CRT || H || Z
```

其长度、字段和验证规则由 core 规范定义。本文把 `Certificate` 视为
不透明字节串 `C`，令 `n = len(C)`。

所有多字节整数均为无符号小端序。

## 2. Crockford Base32

### 2.1 字母表

```
0123456789ABCDEFGHJKMNPQRSTVWXYZ
```

编码：

1. 从 `C` 的第一个字节开始，按大端位序取 8 bit；
2. 每 5 bit 输出一个字符；
3. 末尾不足 5 bit 时右侧补零，输出一个字符；
4. 不加 `=` 填充。

输出长度为：

```
ceil(8 * n / 5)
```

字符一律大写，不插入空格、连字符或换行。显示层可以把输出按每 5 个
字符分组，但分组不属于数据。

### 2.2 解码

解码器必须：

- 接受 ASCII 大写字母和数字；
- 忽略 ASCII 空格和 `-`；
- 把 `I`、`L` 映射为 `1`，把 `O` 映射为 `0`；
- 拒绝字母表外的字符；
- 拒绝非零的尾部填充 bit；
- 不要求输入包含分组空格。

解码结果必须逐字节等于原 `C`。

## 3. Data Matrix 分片

### 3.1 分片格式

每个分片载荷为：

```
total(2 B, LE)
|| index(2 B, LE)
|| data
|| crc32(4 B, LE)
```

- `total`：分片总数 `N`；
- `index`：从 0 开始的片号；
- `data`：`C` 的连续切片；
- `crc32`：CRC-32/ISO-HDLC，覆盖 `total || index || data`。

CRC 参数：

```
width        = 32
polynomial   = 0x04C11DB7 (reflected 0xEDB88320)
initial      = 0xFFFFFFFF
xorout       = 0xFFFFFFFF
reflect in   = true
reflect out  = true
```

`crc32` 按小端序写入 4 B。

### 3.2 分片规则

```
N = ceil(n / chunk)
```

- 第 `i` 片的数据为 `C[i*chunk : min((i+1)*chunk, n)]`；
- 最后一片可以短于 `chunk`；
- 不允许空片；
- `N` 必须在该配置的最大分片数以内。

### 3.3 Data Matrix 配置

| 配置 | 符号 | 数据片长 `chunk` | 最大分片数 | 分片载荷上限 | 静区 |
|---|---|---:|---:|---:|---:|
| `DM52` | ECC 200 52×52 | 120 B | 8 | 128 B | 2 模块 |
| `DM64` | ECC 200 64×64 | 160 B | 8 | 168 B | 2 模块 |

- 使用 ECC 200 byte mode；
- 不使用 Data Matrix 结构化追加；
- 分片边界由本规范定义，不由符号层定义；
- 每个分片是独立的 Data Matrix 符号。

## 4. 重组

验证方必须：

1. 检查 `total` 在 1..8；
2. 检查 `index` 在 0..total-1；
3. 检查所有片都出现且无重复；
4. 对每片重算 CRC-32，要求一致；
5. 按 `index` 升序拼接 `data`；
6. 要求重组结果逐字节等于原 `C`；
7. 任意缺失、重复、越界、CRC 错误或长度错误都整体失败。

Base32 与 Data Matrix 是同一证书的两种编码；不得混用两个来源的字节。

## 5. 一致性

实现必须通过：

- Base32 编码/解码往返；
- 任意字节串的分片/重组往返；
- 分片 CRC 篡改拒绝；
- 分片缺失、重复、索引越界拒绝；
- `DM52` 与 `DM64` 配置边界；
- 测试向量中的证书、Base32 和分片。

测试向量见 [02-vectors.md](02-vectors.md)。
